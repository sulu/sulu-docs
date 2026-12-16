NotifierBundle
==============

The ``SuluNotifierBundle`` sends a notification to chat or by email when a configured event is dispatched,
for example when a page is modified or a workflow transition is applied. It builds on the `Symfony Notifier`_, so
every Symfony chat transport can be used. Available since Sulu 3.1.

Installation
------------

The bundle is optional and requires ``symfony/notifier`` and at least one transport. The examples use Slack. Install
``symfony/mailer`` as well to send emails:

.. code-block:: bash

    composer require symfony/notifier symfony/slack-notifier

Register the bundle in ``config/bundles.php``:

.. code-block:: php

    Sulu\Notifier\Infrastructure\Symfony\HttpKernel\SuluNotifierBundle::class => ['all' => true],

Configuration
-------------

Configure the chat transport in the Symfony Notifier configuration:

.. code-block:: yaml

    # config/packages/notifier.yaml
    framework:
        notifier:
            chatter_transports:
                slack: '%env(SLACK_DSN)%'

Then map each channel to the events that should be sent to it. A channel is ``chat/<transport name>``:

.. code-block:: yaml

    # config/packages/sulu_notifier.yaml
    sulu_notifier:
        channels:
            'chat/slack':
                - Sulu\Page\Domain\Event\PageModifiedEvent
                - Sulu\Page\Domain\Event\PageWorkflowTransitionAppliedEvent
                - Sulu\Article\Domain\Event\ArticleWorkflowTransitionAppliedEvent

Only events whose class is listed are sent, a subclass of a listed event has to be listed itself.

Email
^^^^^

The channel ``email`` sends the notification by email. Symfony needs an address for it, so list the recipients. Every
recipient gets its own email. The sender comes from the configuration of the mailer:

.. code-block:: yaml

    # config/packages/sulu_notifier.yaml
    sulu_notifier:
        mailer:
            envelope:
                recipients:
                    - team@example.org
        channels:
            'email':
                - Sulu\Page\Domain\Event\PageModifiedEvent

Without a recipient, the email channel sends nothing and Sulu logs an error.

Message format
--------------

For every event that extends the ``DomainEvent`` of the :doc:`activity`, the notification consists of:

- the subject, translated from ``sulu_notifier.subject.<resourceKey>.<eventType>``, e.g. "Page modified"
- the content, which is the description of the activity log, translated from
  ``sulu_activity.description.<resourceKey>.<eventType>``, followed by a link to the resource in the administration
  interface when the resource has a ``detail`` view

Other events fall back to a notification that contains only the class name of the event. The texts are translated into
the default locale of the application (``framework.default_locale``).

Sulu renders the notification for each channel:

- ``chat/slack``: the subject as a heading, the content as text and a button "Open" that links to the resource. The
  button is left out when there is no link. This needs ``symfony/slack-notifier``.
- ``email``: the subject as a heading, the content and the same button, as html with a plain text part.
- every other channel: the subject and the content as plain text, with the link appended.

.. note::

    How a plain text notification is shown is up to the transport. Many chat transports, e.g. Discord, Telegram or
    Microsoft Teams, send only the subject. `Render per channel`_ to send more to them.

Customize the message
---------------------

Change the texts
^^^^^^^^^^^^^^^^

Subject and description are translations in the ``admin`` domain. Override them in the translation files of the
project, e.g. ``translations/admin.en.json``:

.. code-block:: json

    {
        "sulu_notifier.subject.pages.modified": "Page updated",
        "sulu_activity.description.pages.modified": "{userFullName} updated \"{resourceTitle}\" ({resourceLocale})"
    }

The description translation is shared with the activity log in the administration interface.

Change the email template
^^^^^^^^^^^^^^^^^^^^^^^^^

The html of the email is the Twig template ``@SuluNotifier/email/notification.html.twig``. It needs the
``TwigBundle``. To change it, create the same file in the ``templates`` folder of the project:

.. code-block:: text

    templates/bundles/SuluNotifierBundle/email/notification.html.twig

The template has the blocks ``heading``, ``content`` and ``button``. Extend the original to change only one of them:

.. code-block:: html+twig

    {% extends '@!SuluNotifier/email/notification.html.twig' %}

    {% block heading %}
        <h1 style="color: #cc0000">{{ subject }}</h1>
    {% endblock %}

The template gets the variables ``subject``, ``description``, ``link`` (``null`` unless it is an ``http(s)`` url),
``buttonLabel`` and ``data``, which is the ``NotificationData``. Twig escapes the values. The plain text part of the
email is not part of the template.

Render per channel
^^^^^^^^^^^^^^^^^^

To change the layout of one channel, create a service that implements the `NotificationRendererInterface`_. Sulu
collects the content of the event in a ``NotificationData`` and the renderer turns it into the notification of one
channel. With autoconfiguration the service is registered automatically and runs before the renderers of Sulu for
Slack, email and plain text. For each channel of an event the first renderer that supports the data and the channel is used, so the message
of every channel can look different.

The ``NotificationData`` contains the translated ``subject`` and ``description``, the ``link`` to the resource in the
administration interface and the ``eventType``, ``resourceKey``, ``resourceId``, ``resourceTitle``,
``resourceLocale``, ``user`` and ``context`` of the event. Nothing in it is escaped.

The renderer returns a ``Notification`` of Symfony. Sulu sets the channel on it, so the renderer does not have to. The ``ChatNotification`` of Sulu wraps
a finished ``ChatMessage``, for example with `Slack blocks`_:

.. code-block:: php

    <?php

    namespace App\Notifier;

    use Sulu\Notifier\Application\Notification\ChatNotification;
    use Sulu\Notifier\Application\Notification\NotificationData;
    use Sulu\Notifier\Application\Renderer\NotificationRendererInterface;
    use Symfony\Component\Notifier\Bridge\Slack\Block\SlackActionsBlock;
    use Symfony\Component\Notifier\Bridge\Slack\Block\SlackHeaderBlock;
    use Symfony\Component\Notifier\Bridge\Slack\SlackOptions;
    use Symfony\Component\Notifier\Message\ChatMessage;
    use Symfony\Component\Notifier\Notification\Notification;

    class SlackWorkflowRenderer implements NotificationRendererInterface
    {
        public function supports(NotificationData $data, string $channel): bool
        {
            return 'chat/slack' === $channel
                && \str_starts_with($data->eventType ?? '', 'workflow_transition.');
        }

        public function render(NotificationData $data, string $channel): Notification
        {
            $options = (new SlackOptions())
                ->block(new SlackHeaderBlock($this->escape($data->subject)));

            if (null !== $data->link) {
                $options->block((new SlackActionsBlock())->button('Open in admin', $data->link));
            }

            return new ChatNotification(new ChatMessage($this->escape($data->subject), $options), [$channel]);
        }

        private function escape(string $value): string
        {
            return \str_replace(['&', '<', '>'], ['&amp;', '&lt;', '&gt;'], $value);
        }
    }

.. note::

    The data is not escaped, because only the renderer knows the markup of its channel. Escape ``&``, ``<`` and ``>``
    for Slack, so that the title of a resource cannot add mentions or links to the message. The renderer of Sulu that
    is used for all other events escapes them for every channel that starts with ``chat``.

Take over the whole notification
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To take over the whole notification of an event, for example for an event that is not a ``DomainEvent``, create a
service that implements the `EventNotificationFactoryInterface`_. The first factory that supports an event creates the
notification, one for all channels of the event. With autoconfiguration the service is registered automatically and
runs before the data factories and renderers of Sulu.

The factory returns a ``Notification`` of Symfony:

.. code-block:: php

    <?php

    namespace App\Notifier;

    use Sulu\Notifier\Application\Factory\EventNotificationFactoryInterface;
    use Sulu\Page\Domain\Event\PageWorkflowTransitionAppliedEvent;
    use Symfony\Component\Notifier\Notification\Notification;

    class PageWorkflowNotificationFactory implements EventNotificationFactoryInterface
    {
        public function supports(object $event): bool
        {
            return $event instanceof PageWorkflowTransitionAppliedEvent;
        }

        /**
         * @param list<string> $channels
         */
        public function create(object $event, array $channels): Notification
        {
            \assert($event instanceof PageWorkflowTransitionAppliedEvent);

            return new PageWorkflowNotification(
                \sprintf('%s: %s', $event->getWorkflowTransitionName(), $event->getResourceTitle()),
                $channels,
            );
        }
    }

To control the layout per transport, e.g. with `Slack blocks`_, let the notification implement the
``ChatNotificationInterface`` of Symfony. Returning ``null`` keeps the default message of the transport:

.. code-block:: php

    <?php

    namespace App\Notifier;

    use Symfony\Component\Notifier\Bridge\Slack\Block\SlackHeaderBlock;
    use Symfony\Component\Notifier\Bridge\Slack\SlackOptions;
    use Symfony\Component\Notifier\Message\ChatMessage;
    use Symfony\Component\Notifier\Notification\ChatNotificationInterface;
    use Symfony\Component\Notifier\Notification\Notification;
    use Symfony\Component\Notifier\Recipient\RecipientInterface;

    class PageWorkflowNotification extends Notification implements ChatNotificationInterface
    {
        public function asChatMessage(RecipientInterface $recipient, ?string $transport = null): ?ChatMessage
        {
            if ('slack' !== $transport) {
                return null;
            }

            return new ChatMessage(
                $this->getSubject(),
                (new SlackOptions())->block(new SlackHeaderBlock($this->getSubject())),
            );
        }
    }

The ``$transport`` is the name of the transport in the Symfony configuration. See the `Symfony documentation`_ for
more details.

.. note::

    The notifications of Sulu escape ``&``, ``<`` and ``>`` in values like the title of a resource, so that they cannot
    add mentions or links to a Slack message. Do the same in your own notification when it uses Slack markup.

A renderer finds the deep link to a resource in ``$data->link``. A factory can generate it with the
``Sulu\Bundle\AdminBundle\Admin\View\ResourceViewUrlGeneratorInterface`` service, which only exists in
the admin context:

.. code-block:: php

    $link = $this->resourceViewUrlGenerator->generate(
        $event->getResourceKey(),
        'detail',
        \array_filter([
            'id' => $event->getResourceId(),
            'webspace' => $event->getResourceWebspaceKey(),
            'locale' => $event->getResourceLocale(),
        ]),
        UrlGeneratorInterface::ABSOLUTE_URL,
    );

.. _Symfony Notifier: https://symfony.com/doc/current/notifier.html
.. _Slack blocks: https://api.slack.com/block-kit
.. _NotificationRendererInterface: https://github.com/sulu/sulu/blob/3.1/packages/notifier/src/Application/Renderer/NotificationRendererInterface.php
.. _EventNotificationFactoryInterface: https://github.com/sulu/sulu/blob/3.1/packages/notifier/src/Application/Factory/EventNotificationFactoryInterface.php
.. _Symfony documentation: https://symfony.com/doc/current/notifier.html#customize-notification-messages

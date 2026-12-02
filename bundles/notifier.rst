NotifierBundle
==============

The ``SuluNotifierBundle`` sends a chat notification when a configured event is dispatched, for example
when a page is modified or a workflow transition is applied. It builds on the `Symfony Notifier`_, so
every Symfony chat transport can be used. Available since Sulu 3.1.

Installation
------------

The bundle is optional and requires ``symfony/notifier`` and at least one chat transport:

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

Message format
--------------

For every event that extends the ``DomainEvent`` of the :doc:`activity`, the notification consists of:

- the subject, translated from ``sulu_notifier.subject.<resourceKey>.<eventType>``, e.g. "Page modified"
- the content, which is the description of the activity log, translated from
  ``sulu_activity.description.<resourceKey>.<eventType>``, followed by a link to the resource in the administration
  interface when the resource has a ``detail`` view

Other events fall back to a notification that contains only the class name of the event. The texts are translated into
the default locale of the application (``framework.default_locale``).

.. note::

    How a notification is rendered is up to the transport. Slack shows the subject and the content, but many chat
    transports, e.g. Discord, Telegram or Microsoft Teams, send only the subject. `Build your own notification`_ to
    send more to them.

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

Build your own notification
^^^^^^^^^^^^^^^^^^^^^^^^^^^

To change the content or the layout of the message, create a service that implements the
`EventNotificationFactoryInterface`_. The first factory that supports an event creates the notification.
With autoconfiguration the service is registered automatically and runs before the factories of Sulu.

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

The deep link to a resource can be generated with the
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
.. _EventNotificationFactoryInterface: https://github.com/sulu/sulu/blob/3.1/packages/notifier/src/Application/Factory/EventNotificationFactoryInterface.php
.. _Symfony documentation: https://symfony.com/doc/current/notifier.html#customize-notification-messages

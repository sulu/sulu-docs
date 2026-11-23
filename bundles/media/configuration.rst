Configuration
=============

The SuluMediaBundle can be configured the following way:

.. code-block:: yaml

    # config/packages/sulu_media.yaml
    sulu_media:
        adapter: 'auto' # Can be set to a fixed adapter with 'gd', 'vips' or 'imagick'
        upload:
            max_filesize: 256 # Max upload filesize (in MB)
            blocked_file_types: # Will prevent the user from uploading files with those mime types
                - video/x-flv
                - video/mp4
                - video/MP2T
                - video/3gpp
                - video/quicktime
                - video/x-msvideo
                - video/x-ms-wmv

Limiting the parallel image generation
--------------------------------------

Available since Sulu 3.1. Image formats are generated on the fly the first time
they are requested. When many uncached formats are requested at once (e.g. when
a large media collection is opened in the administration interface for the first
time), every PHP worker generates an image at the same time, which can exhaust
the memory of the server. The ``parallel_image_generation.limit`` option limits
the number of HTTP requests generating an image concurrently; the other requests
wait for a free slot before their image is generated:

.. code-block:: yaml

    # config/packages/sulu_media.yaml
    sulu_media:
        format_manager:
            parallel_image_generation:
                limit: 4

The limit is shared between all the PHP workers of the application through a
semaphore of the `Symfony Semaphore component`_, using the storage configured
under ``framework.semaphore``. The ``lock://`` storage works out of the box,
without any extra service:

.. code-block:: bash

    composer require symfony/semaphore symfony/lock

.. code-block:: yaml

    # config/packages/lock.yaml
    framework:
        lock: '%env(LOCK_DSN)%'

    # config/packages/semaphore.yaml
    framework:
        semaphore: 'lock://'

The ``lock://`` storage requires ``symfony/semaphore`` 8.1. On older versions,
configure a Redis DSN instead (``semaphore: 'redis://localhost'``).

When no slot becomes available within 20 seconds, the request fails with a
``503 Service Unavailable`` response: the limit protects the server, generating
the image anyway would defeat it. A slot that is never released, e.g. because
the PHP worker holding it was killed, is freed automatically after one minute.

.. _`Symfony Semaphore component`: https://symfony.com/doc/current/components/semaphore.html

Content locales
---------------

Available since Sulu 3.1. Media files have a "Content languages" field, which
records the locales the file itself is in, independent of the locale of the page
it is used on (e.g. a French datasheet placed on a German page). The field is
optional, accepts multiple values and is kept when a new version of the file is
uploaded. The media overview can be filtered by it, including media without any
value.

By default, the selectable locales are the locales of the webspaces. The
``content_locales`` option replaces them with a fixed list:

.. code-block:: yaml

    # config/packages/sulu_media.yaml
    sulu_media:
        content_locales: ['de', 'en', 'fr', 'it']

The administration interface shows each code with its localized name (``de_at``
becomes "German (Austria)"). The stored codes are available in the media data
of the API and in Twig:

.. code-block:: twig

    {{ media.contentLocales|join(', ') }}

Media validity
--------------

Available since Sulu 3.1. A media can carry an optional validity period, e.g.
the term of a license, with a "Validity From" and a "Validity To" date. The
dates are for information only: they have no effect on how long the media is
available. Both dates are optional, the end cannot be before the start, and
they are kept when a new version of the file is uploaded.

The fields are hidden in the administration interface by default. The
``validity`` option shows them in the media details:

.. code-block:: yaml

    # config/packages/sulu_media.yaml
    sulu_media:
        validity: true

The API accepts and returns the dates as ``validFrom`` and ``validTo`` in the
``Y-m-d`` format regardless of this option; ``null`` or an empty string clears
them. In Twig they are available as date objects:

.. code-block:: twig

    {% if media.validTo %}
        {{ media.validTo|date('d.m.Y') }}
    {% endif %}

Origin and AI disclosure
------------------------

Available since Sulu 2.6.26 and 3.0.9. The media details have an "Origin" field with the values "Created by humans"
(``human_created``), "Created by AI" (``ai_generated``), "Modified by AI" (``ai_modified``) and "Unknown"
(``unknown``, the default). "Created by AI" and "Modified by AI" show an "AI Disclosure" section:

.. list-table::
    :header-rows: 1

    * - Field
      - Description
    * - Disable AI Hint
      - Confirms that the media file needs no label under the EU AI Act. Hides the two fields below.
    * - AI hint text
      - The text of the hint, set per locale.
    * - Icon variant
      - ``auto``, ``light`` or ``dark``.

The values are stored per file version in the ``origin``, ``aiDisclosureDisabled`` and ``aiDisclosureIconVariant``
columns of ``me_file_versions``, and in the ``aiDisclosureText`` column of ``me_file_version_meta``. The media API
returns them under the same names. Update the schema of your database after updating, with the
``doctrine:schema:update`` or the ``doctrine:migrations:diff`` command.

Sulu shows no hint on the website. Templates read ``origin``, ``aiDisclosureDisabled``, ``aiDisclosureText`` and
``aiDisclosureIconVariant`` from the media object. Label images are in ``/bundles/sulumedia/images/ai-label/``.

.. _media-classifications:

Media classifications
---------------------

Available since Sulu 3.1. A media can be assigned to a project-defined
classification, e.g. a data sheet or a warranty certificate. The
classifications are configured with the translation key of their title in the
``admin`` domain; a key starts with a letter and consists of up to 191
letters, digits, ``_`` or ``-``:

.. code-block:: yaml

    # config/packages/sulu_media.yaml
    sulu_media:
        classifications:
            data_sheet: app.data_sheet
            warranty_certificate: app.warranty_certificate

With at least one classification configured, the media details show a
classification select, which also offers "No classification". The value is
stored per file version: a new version starts with the classification of the
previous one, older versions keep theirs. The API accepts and returns it as
``classification``; ``null`` or an empty string clears it.

The ``classifications`` parameter of the :doc:`media_selection
<../../reference/property-types/media_selection>` and
:doc:`single_media_selection <../../reference/property-types/single_media_selection>`
property types restricts the selectable media to the given classifications:

.. code-block:: xml

    <property name="datasheet" type="single_media_selection">
        <params>
            <param name="classifications" value="data_sheet"/>
        </params>
    </property>

The media list API accepts the same filter as the ``classifications`` query
parameter, several classifications separated by commas.

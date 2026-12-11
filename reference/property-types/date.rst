Date
====

Description
-----------

Shows an input field with an attached date picker for selecting a date.

Parameters
----------

.. list-table::
    :header-rows: 1

    * - Parameter
      - Type
      - Description
    * - min
      - string
      - The only supported value is ``now``. Earlier days are disabled in the date picker and a typed value before it is marked as invalid.
        This is a hint for the editor in the administration interface and does not validate the saved value.

Example
-------

.. code-block:: xml

    <property name="date" type="date">
        <meta>
            <title lang="en">Date</title>
        </meta>

        <params>
            <param name="min" value="now"/>
        </params>
    </property>

Twig
----

.. code-block:: twig

    {{ content.date }}

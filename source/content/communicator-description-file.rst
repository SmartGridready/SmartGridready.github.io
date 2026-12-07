.. _communicator:

:term:`Communicator` Description File
=============================================================
:ref:`Target audience : <table-1>` |supplier| |grid| |dev|

A :term:`Communicator` description file contains information about the :term:`Communicator` and the
:term:`Functional Profiles` that the :term:`Communicator` is able to control.

This allows to find matching products that can be used by the communicator.

General Structure
-----------------

The communicator description is structured on three levels:

* Communicator information concerning manufacturer and product data, and the supported transport services
* A list of supported :term:`Functional Profiles`
* For each :term:`Functional Profile`, a list of :term:`Data Points` with generic data types

The figure below shows the entity relation model of the communicator description.

.. figure:: images/communicator.drawio.png
   :alt: Communicator Entity Relation

   Communicator Entity Relation

The communicator description is an XML file with the root element ``<communicatorFrame>``, defined by the
SmartGridready XML Schema (``SchemaDatabase/SGr/Communicator/CommunicatorFrame.xsd``). The available communicator
descriptions are located in
`Communicators <https://github.com/SmartGridready/SGrSpecifications/tree/master/XMLInstances/Communicators>`_.

.. code-block:: xml

    <communicatorFrame xmlns="http://www.smartgridready.com/ns/V0/">
        <communicatorName>...</communicatorName>
        <manufacturerName>...</manufacturerName>
        <releaseNotes>...</releaseNotes>
        <specificationOwnerIdentification>...</specificationOwnerIdentification>
        <communicatorInformation>...</communicatorInformation>
        <genericAttributeList>...</genericAttributeList>
        <functionalProfileListElement>...</functionalProfileListElement>
        <functionalProfileListElement>...</functionalProfileListElement>
    </communicatorFrame>

Communicator Description File Elements
--------------------------------------

General Information
^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Element
      - Description
    * - ``<communicatorName>``
      - Name of the :term:`Communicator` in the context of the manufacturer.
    * - ``<manufacturerName>``
      - Optional. Name of the manufacturer or OEM.
    * - ``<releaseNotes>``
      - Publication state and change log, see :ref:`communicator_release_notes`.
    * - ``<specificationOwnerIdentification>``
      - Owner of the declaration (normally identical to the manufacturer, but different for 3rd party declarations).
        The number is assigned by the SmartGridready declaration office.
    * - ``<communicatorInformation>``
      - General information about the :term:`Communicator`, see :ref:`communicator_information`.
    * - ``<genericAttributeList>``
      - Optional. List of the names of the generic attributes supported by the :term:`Communicator`,
        see :ref:`generic_attributes`.
    * - ``<functionalProfileListElement>``
      - Can occur multiple times. A :term:`Functional Profile` supported by the :term:`Communicator`,
        see :ref:`communicator_functional_profiles`.

.. _communicator_release_notes:

Release Notes
^^^^^^^^^^^^^

The release note section contains meta data that describe history and current state of the communicator
description.

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Element
      - Description
    * - ``<state>``
      - One of ``Draft``, ``Review``, ``Published``, ``Revoked``.
    * - ``<remarks>``
      - Optional, arbitrary text. Can be useful e.g. during draft phase.
    * - ``<changeLog>``
      - Optional, can occur multiple times. Contains the release notes of a version with ``<version>``, ``<date>``,
        ``<author>`` and ``<comment>``.

.. _communicator_information:

Communicator Information
^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Element
      - Description
    * - ``<alternativeNames>``
      - Optional. Names used in other standards like EEBUS, IEC 61850, SAREF4ENER etc.,
        see :ref:`alternative_names`.
    * - ``<legibleDescription>``
      - Optional, can occur once per language. Published and printable information about the :term:`Communicator`.
    * - ``<supportedTransportServices>``
      - The transport services supported by the :term:`Communicator`, see :ref:`communicator_transport_services`.
    * - ``<communicatorCategory>``
      - The type of the :term:`Communicator`. One of ``SmartHome``, ``LightControl``, ``PowerBalancer``,
        ``AccountingSystem``.
    * - ``<versionNumber>``
      - Version of the communicator description.
    * - ``<brandName>``
      - Optional. Branding information.
    * - ``<manufacturerSpecificationIdentification>``
      - Optional. The manufacturer's specification identifier.
    * - ``<manufacturerLabel>``
      - Optional. The manufacturer's label of the :term:`Communicator`.
    * - ``<generalRemarks>``
      - Optional. Remarks and disclaimer statements of the author.
    * - ``<levelOfOperation>``
      - Optional. Level of control defining the complexity, see :ref:`level_of_operation`. It is defined by the
        highest level of the :term:`Functional Profiles` supported by the :term:`Communicator`.
    * - ``<isLocalControl>``
      - ``true`` if the services are provided within the local area, ``false`` if the service is based on a cloud.

.. _communicator_transport_services:

Transport Services
^^^^^^^^^^^^^^^^^^

The ``<supportedTransportServices>`` element contains one ``<transportService>`` element per supported transport
service. Each ``<transportService>`` contains one of:

* ``<modbus>`` : a Modbus interface type, see :ref:`<modbusInterfaceDescription>`, e.g. ``RTU`` or ``TCPIP``.
* ``<rest>`` : a REST API interface type, see :ref:`<restApiInterfaceDescription>`, e.g. ``URI``.
* ``<messaging>`` : a messaging platform, see :ref:`<messagingInterfaceDescription>`, e.g. ``MQTT5``.

Example:

.. code-block:: xml

    <supportedTransportServices>
        <transportService>
            <modbus>TCPIP</modbus>
        </transportService>
        <transportService>
            <rest>URI</rest>
        </transportService>
    </supportedTransportServices>

.. _communicator_functional_profiles:

Functional Profiles
^^^^^^^^^^^^^^^^^^^

Each ``<functionalProfileListElement>`` describes a :term:`Functional Profile` supported by the :term:`Communicator`.
Unlike in a :term:`Product Description File`, there is no enclosing ``<functionalProfileList>`` element, and the
:term:`Functional Profile` elements are direct children of the ``<functionalProfileListElement>``:

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Element
      - Description
    * - ``<functionalProfileName>``
      - Instance name of the :term:`Functional Profile`.
    * - ``<functionalProfileIdentification>``
      - Identification of the standardized :term:`Functional Profile` (specification owner, category, type, level of
        operation and version). It must match a published :term:`Functional Profile`,
        see :ref:`functional-profiles`.
    * - ``<alternativeNames>``
      - Optional. Names used in other standards, see :ref:`alternative_names`.
    * - ``<legibleDescription>``
      - Optional, can occur once per language. Description of the :term:`Functional Profile`.
    * - ``<programmerHints>``
      - Optional, can occur multiple times, once per language. Contains details for the programmer.
    * - ``<dataPointListElement>``
      - Optional, can occur multiple times. A :term:`Data Point` of the :term:`Functional Profile`,
        see :ref:`communicator_data_points`.

Example:

.. code-block:: xml

    <functionalProfileListElement>
        <functionalProfileName>ActivePowerAC</functionalProfileName>
        <functionalProfileIdentification>
            <specificationOwnerIdentification>0</specificationOwnerIdentification>
            <functionalProfileCategory>Metering</functionalProfileCategory>
            <functionalProfileType>ActivePowerAC</functionalProfileType>
            <levelOfOperation>m</levelOfOperation>
            <versionNumber>
                <primaryVersionNumber>1</primaryVersionNumber>
                <secondaryVersionNumber>1</secondaryVersionNumber>
                <subReleaseVersionNumber>0</subReleaseVersionNumber>
            </versionNumber>
        </functionalProfileIdentification>
    </functionalProfileListElement>

.. _communicator_data_points:

Data Points
^^^^^^^^^^^

Each ``<dataPointListElement>`` contains a ``<dataPoint>`` element with the generic description of a :term:`Data Point`
of the standardized :term:`Functional Profile`, and an optional ``<genericAttributeList>``. The ``<dataPoint>``
element has the same structure as in a :term:`Product Description File` (name, data direction, data type, unit,
description, ``<programmerHints>`` etc.), but without any transport-specific configuration.
See :ref:`<dataPointListElement>`.

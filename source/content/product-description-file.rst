.. _product-description-eid:

:term:`Product Description File`
==================================================================
:ref:`Target audience : <table-1>` |planner| |supplier| |grid| |dev|

Introduction
------------

The :term:`Product Description File` contains the information needed to describe the :term:`Product` and use it
through the generic SmartGridready API.

This allows potential :term:`Communicator` devices such as :term:`EMS` to easily integrate, implement, or access
any SmartGridready certified product through a standardized set of functionalities.

The :term:`Product Description File` contains:

* General information about the :term:`Product` such as product name, description or the product supplier.
* The configuration parameters needed to operate the product.
* The communication interface/protocol that is used to read values from and control the :term:`Product`. Supported
  interfaces/protocols are:

  * Modbus
  * Http/REST
  * MQTT

* The :term:`Functional Profiles` that are supported by the :term:`Product`
* The :term:`Data Points` that are provided by the :term:`Product`

:numref:`figure_product_description_file_structure` shows the structure of a :term:`Product Description File`:

.. _figure_product_description_file_structure:

.. figure:: images/product.drawio.png
    :alt: :term:`Product Description File` Structure

    :term:`Product Description File` Structure


The :term:`Product Description File` is an XML file, defined by the SmartGridready XML Schema (XSD) which builds
the core of the SmartGridready Specification. You find the according resources on Github within SmartGridready
project `SGrSpecifications <https://github.com/SmartGridready/SGrSpecifications/>`_:

* SGr XML Schema (XSD): `Schema Database <https://github.com/SmartGridready/SGrSpecifications/tree/master/SchemaDatabase>`_.
* :term:`Product Description Files` : `External Interfaces <https://github.com/SmartGridready/SGrSpecifications/tree/master/XMLInstances/ExtInterfaces>`_

:term:`Product Description File` content
----------------------------------------

The following chapters describe the term:`Product Description File` (:term:`EID`) content und and are intended provide
a guide for :term:`EID` creators.

General Information
^^^^^^^^^^^^^^^^^^^

This chapter describes the XML elements that provide general information


<deviceName>
""""""""""""

The name and optionally the model of the device.

Example:

.. code-block:: xml

  <deviceName>
    CLEMAP Energy Monitor
  </deviceName>


<manufacturerName>
""""""""""""""""""

The name of the manufacturer

Example:

.. code-block:: xml

  <manufacturerName>
    CLEMAP
  </manufacturerName>

<specificationOwnerIdentification>
""""""""""""""""""""""""""""""""""

Identifies the owner of the declaration. This is normally the manufacturer, but can differ for 3rd party
declarations. The number is assigned by the SmartGridready declaration office.

Example:

.. code-block:: xml

  <specificationOwnerIdentification>0</specificationOwnerIdentification>

<releaseNotes>
""""""""""""""

The publication status and release version of the :term:`EID`, together with the publisher.

Example:

.. code-block:: xml

  <releaseNotes>
    <state>Published</state>
    <changeLog>
        <version>1.0.0</version>
        <date>2024-01-24</date>
        <author>Jane Doe, Acme</author>
        <comment>Published</comment>
    </changeLog>
  </releaseNotes>

.. _<deviceInformation>:

<deviceInformation>
"""""""""""""""""""

Common device information, together with a legible description.

Explanations of the child elements (all elements are optional, except ``<deviceCategory>`` and ``<isLocalControl>``):

* **<alternativeNames>**: names of the :term:`Product` used in other standards, see :ref:`alternative_names`.
* **<legibleDescription>**: The CDATA[[]] container allows formatting text with HTML syntax. This is used for the
  :term:`Product` description text in the `SGr library <https://library.smartgridready.ch/>`_. Can occur once per
  language.
* **<deviceCategory>**: The type of the :term:`Product`, see :ref:`device_category`.
* **<isLocalControl>**: ``true`` if the services are provided within the local area (e.g. local network), ``false``
  if the service is based on a cloud.
* **<softwareRevision>**: software version of the :term:`Product` this :term:`EID` applies to.
* **<hardwareRevision>**: hardware version of the :term:`Product` this :term:`EID` applies to.
* **<brandName>**: brand name of the :term:`Product`.
* **<powerSource>**: power supply type. One of ``unknown``, ``mains1Phase``, ``mains3Phase``,
  ``mains1Phase, mains3Phase``, ``battery``, ``dc``.
* **<nominalPower>**: nominal power of the device (installation).
* **<manufacturerSpecificationIdentification>**: the manufacturer's specification identifier.
* **<manufacturerLabel>**: the manufacturer's label of the device.
* **<generalRemarks>**: remarks and disclaimer statements of the :term:`EID` author.
* **<levelOfOperation>** see :ref:`level_of_operation`. The level of operation of the :term:`Product` is defined by the
  highest level of its :term:`Functional Profiles`.
* **<versionNumber>**: version of the :term:`EID`. The first two parts (``primaryVersionNumber`` and
  ``secondaryVersionNumber``) must match the version in the file name (see :ref:`eid_file_naming`).
* **<testState>**: test state of the :term:`EID`. One of ``None``, ``Tested``, ``Confirmed``, ``Verified``.
* **<programmerHints>**: additional device-specific implementation hints. Can occur once per language.

Example:

.. code-block:: xml

  <deviceInformation>
    <legibleDescription>
      <textElement>CDATA[[Some device description ... <p> ... ]]</textElement>
      <language>de</language>
      <uri>https://www.clemap.com/...</uri>
    </legibleDescription>
    <deviceCategory>
        SubMeterElectricity
    </deviceCategory>
    <isLocalControl>false</isLocalControl>
    <softwareRevision>1.0.0</softwareRevision>
    <hardwareRevision>1.0.0</hardwareRevision>
    <manufacturerSpecificationIdentification>
        CLEMAP
    </manufacturerSpecificationIdentification>
    <levelOfOperation>m</levelOfOperation>
    <versionNumber>
      <primaryVersionNumber>1</primaryVersionNumber>
      <secondaryVersionNumber>0</secondaryVersionNumber>
      <subReleaseVersionNumber>0</subReleaseVersionNumber>
    </versionNumber>
    <testState>Verified</testState>
  </deviceInformation>


.. _device_category:

Device Category
"""""""""""""""

The ``<deviceCategory>`` defines the type of the :term:`Product`. The list of device categories is inherited from the
EEBUS specification. Possible values are:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Device Category
      - Remarks
    * - Battery, BatterySystem
      -
    * - ChargingStation
      - EEBUS: ChargingOutlet
    * - Compressor
      -
    * - DeviceInformation
      -
    * - DHWCircuit, DHWStorage, InstantDHWHeater, SolarDHWStorage
      - Domestic hot water
    * - Dishwasher, Dryer, Washer
      -
    * - ElectricalImmersionHeater
      -
    * - ElectricityGenerationSystem, ElectricityStorageSystem
      -
    * - EV, EVSE
      -
    * - Fan, Pump
      -
    * - GasHeatingAppliance, OilHeatingAppliance
      -
    * - Generic
      -
    * - HeatingBufferStorage, HeatingCircuit, HeatingObject, HeatingZone
      -
    * - HeatPumpAppliance
      -
    * - HeatSinkCircuit, HeatSourceCircuit, HeatSourceUnit, RefrigerantCircuit, SolarThermalCircuit
      -
    * - Household
      -
    * - HVACController, HVACRoom
      -
    * - Inverter, PVSystem
      -
    * - SGCP
      - EEBUS: GridConnectionPointOfPremises
    * - SmartEnergyAppliance
      -
    * - SubMeterElectricity, TemperatureSensor
      -
    * - Actuator, CEM, Controller, DynamicTariff, EnvCondition, FlexBuildingCampus, Metering, Sensor
      - Since specification 0.2.3


.. _alternative_names:

Alternative Names
"""""""""""""""""

The optional ``<alternativeNames>`` element can be used on :term:`Product`, :term:`Functional Profile` and
:term:`Data Point` level. It contains the names used in other standards like EEBUS, IEC 61850, SAREF4ENER, etc.
All child elements are optional:

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Element
      - Description
    * - ``<sLV1Name>``
      - Currently not used. Reserved for legacy compatibility in case elements are renamed in future versions.
    * - ``<workName>``
      - Work name for temporary use.
    * - ``<manufName>``
      - Name used internally by the manufacturer.
    * - ``<iec61850Name>``
      - IEC 61850 terminology.
    * - ``<sarefName>``
      - SAREF for ENER terminology (https://saref.etsi.org).
    * - ``<eebusName>``
      - EEBUS terminology.
    * - ``<sunSpecName>``
      - SunSpec terminology (https://sunspec.org).
    * - ``<hpBwpName>``
      - bwp (German Heat Pump Association) terminology for HVAC.
    * - ``<en17609Name>``
      - EN 17609 terminology.



Configuration List
^^^^^^^^^^^^^^^^^^

.. _<configurationList>:

<configurationList>
"""""""""""""""""""

The configuration list element lists the configuration values that must be provided for :term:`EID` when
installing/instantiating a device.

Each configuration value listed in the configuration values has somewhere a placeholder with the same
name in the :term:`EID` which is replaced with the configuration value when installing/instantiating a device
using the :term:`EID`.

As an example, the configuration entry:

.. code-block:: xml

    <configurationListElement>
      <name>ipaddress</name>
      <dataType>
        <string/>
      </dataType>
    </configurationListElement>

corresponds to a placeholder ``{{ipaddress}}`` used elsewhere in the :term:`EID`. This placeholder will be replaced
with the actual configuration value during installation or instantiation.

This convention enables the use of the same :term:`EID` for multiple device instances by parameterizing instance-specific
values.

Each ``<configurationListElement>`` contains:

* ``<name>`` : the key of the configuration value, used in the placeholder ``{{name}}``.
* ``<dataType>`` : the data type of the configuration value.
* ``<defaultValue>`` : optional default value of the configuration value.
* ``<configurationDescription>`` : optional description of the configuration value, once per language (up to 4).
  It contains the description text in ``<textElement>``, the ``<language>`` and a short ``<label>`` to be displayed
  when configuring the device.

Example:

.. code-block:: xml

 <configurationList>
    <configurationListElement>
      <name>ipaddress</name>
      <dataType>
        <string/>
      </dataType>
      <configurationDescription>
        <textElement>Device IP address</textElement>
        <language>en</language>
        <label>IP Address</label>
      </configurationDescription>
      <configurationDescription>
        <textElement>IP Adresse des Gerätes</textElement>
        <language>de</language>
        <label>IP Adresse</label>
      </configurationDescription>
    </configurationListElement>
    <configurationListElement>
 </configurationList>


.. _<interfaceList>:

Interface List
^^^^^^^^^^^^^^

The interface list element lists the communication interfaces supported by the :term:`Product`.

**Supported Interfaces**

* **Modbus**

    * RTU, RTU-ASCII, modbus over serial interface RS232 and RS485.
    * TCPIP, TCPIP-ASCII, RTU-TCPIP
    * UDPIP, UDPIP-ASCII

* **REST-API** HTTP, HTTPS
* **Messaging** MQTT
* **Contact** electrical contacts, see :ref:`<contactInterface>`
* **Generic** no transport service specified, see :ref:`<genericInterface>`

For **Modbus** interfaces, the basic ``<interfaceList>`` is structured as follows:

.. code-block:: xml

    <interfaceList>
        <modbusInterface>
            <modbusInterfaceDescription>
                ...
            </modbusInterfaceDescription>
            <modbusAttributes>
                ...
            </modbusAttributes>
            <functionalProfileList>
                ...
            </functionalProfileList>
            <timeSyncBlockNotification>
                ...
            </timeSyncBlockNotification>
        </modbusInterface>
    </interfaceList>

* ``<modbusInterfaceDescription>`` describes the details needed to setup the communication with the Modbus device.
  See :ref:`<modbusInterfaceDescription>`.
* ``<modbusAttributes>`` contains optional attributes that describe additional modbus properties that
  might be needed to operate. See :ref:`<modbusAttributes>`.
* ``<timeSyncBlockNotification>`` optional, can occur multiple times. Defines a block of registers that is read at
  once and cached. See :ref:`<timeSyncBlockNotification>`.
* ``<functionalProfileList>``. Contains a list of functional profiles supported by the Modbus interface.
  See :ref:`<functionalProfileList>`


For **REST-API** interfaces, the basic ``<interfaceList>`` is structured as follows:

.. code-block:: xml

   <interfaceList>
        <restApiInterface>
            <restApiInterfaceDescription>
            ...
            </restApiInterfaceDescription>
            <functionalProfileList>
            ...
            </functionalProfileList>
        </restApiInterface>
   </interfaceList>

* ``<restApiInterfaceDescription>`` describes the details needed to setup the communication with
  the WEB-/REST- service . See :ref:`<restApiInterfaceDescription>`.
* ``<functionalProfileList>``. Contains a list of supported functional profiles supported by the REST-API interface.
  See :ref:`<functionalProfileList>`.



For **Messaging** interfaces, the basic ``<interfaceList>`` is structured as follows:

.. code-block:: xml

    <interfaceList>
        <messagingInterface>
            <messagingInterfaceDescription>
            ...
            </messagingInterfaceDescription>
            <functionalProfileList>
            ...
            </functionalProfileList>
        </messagingInterface>
    </interfaceList>

* ``<messagingInterfaceDescription>`` describes the details needed to setup the communication with
  the Messaging service such as an MQTT message broker. See :ref:`<messagingInterfaceDescription>`.
* ``<functionalProfileList>``. Contains a list of supported functional profiles supported by the messaging interface.
  See :ref:`<functionalProfileList>`


.. note::

    Although the schema allows more than one interface within the ``<interfaceList>``, it is strongly recommended to
    create a separate :term:`EID` for each communication interface a :term:`Product` supports
    (see :ref:`eid_file_naming` for the optional interface suffix in the file name).

    The current :term:`Communication Handler` libraries `SGrJava <https://github.com/SmartGridready/SGrJava>`_ and `SGrPython <https://github.com/SmartGridready/SGrPython>`_ do support only
    one interface listed within the ``<interfaceList>``.


.. _<modbusInterfaceDescription>:

<modbusInterfaceDescription>
""""""""""""""""""""""""""""

The following basic modbus types can be selected:

* RTU - binary data communication via serial interface RS232 or RS485
* RTU-ASCII - communication via serial interface RS232 or RS485 using ASCII characters
* TCPIP - binary data communication via TCP-IP connection
* TCPIP-ASCII - communication via TCP-IP connection using ASCII characters
* UDPIP - binary communication via UDP IP connection
* UDPIP-ASCII - comunication via UDP IP connection using ASCII characters

For **Modbus RTU** and **Modbus RTU-ASCII** the ``<modbusInterfaceDescription>`` element is structured as follows (sample for
Modbus RTU):

.. code-block:: xml

    <modbusInterfaceDescription>
        <modbusInterfaceSelection>RTU</modbusInterfaceSelection>
        <modbusRtu>
              <slaveAddr>{{slave_id}}</slaveAddr>
              <portName>{{serial_port}}</portName>
              <baudRateSelected>{{serial_baudrate}}</baudRateSelected>
              <byteLenSelected>{{serial_databits}}</byteLenSelected>
              <paritySelected>{{serial_parity}}</paritySelected>
              <stopBitLenSelected>{{serial_stopbits}}</stopBitLenSelected>
              <serialInterfaceCapability>
                <baudRatesSupported>1200</baudRatesSupported>
                <baudRatesSupported>2400</baudRatesSupported>
                <baudRatesSupported>4800</baudRatesSupported>
                <baudRatesSupported>5600</baudRatesSupported>
                <baudRatesSupported>9600</baudRatesSupported>
                <baudRatesSupported>19200</baudRatesSupported>
                <baudRatesSupported>38400</baudRatesSupported>
                <baudRatesSupported>57600</baudRatesSupported>
                <baudRatesSupported>115200</baudRatesSupported>
                <byteLenSupported>8</byteLenSupported>
                <paritySupported>EVEN</paritySupported>
                <paritySupported>NONE</paritySupported>
                <paritySupported>ODD</paritySupported>
                <stopBitLenSupported>1</stopBitLenSupported>
              </serialInterfaceCapability>
        </modbusRtu>
    </modbusInterfaceDescription>

*   ``<modbusInterfaceSelection>``: one of:

    * RTU
    * RTU-ASCII

*   ``<modbusRtu>``: Container for the serial interface properties.
*   ``<slaveAddr>``: Defines the Modbus slave address used by the device.
*   ``<portName>``: Operating system's ame of the serial port to be used (e.g. COM3, /dev/ttyS0)
*   ``<baudRateSelected>``: The baud rate to be used for the serial communication.
*   ``<paritySelected>``: The parity calculation method to be used for the serial communication.
*   ``<stopBitLenSelected>``: The number of stop-bits used for the serial communicaion.
*   ``<serialInterfaceCapability>``: The baud-rates, byte-length, parity calculation methods and stop-bit numbers that
    are supported by the device. These are read-only values and provide information about the :term:`Product` capabilities.


For **Modbus TCP-IP** and **Modbus UDP-IP** the `<modbusInterfaceDescription>` element is structured as follows (sample
for Modbus TCP-IP):

.. code-block:: xml

    <modbusInterfaceDescription>
        <modbusInterfaceSelection>TCPIP</modbusInterfaceSelection>
        <modbusTcp>
            <port>{{ip_port}}</port>
            <address>{{ip_address}}</address>
            <slaveId>{{slave_id}}</slaveId>
        </modbusTcp>
        <firstRegisterAddressIsOne>false</firstRegisterAddressIsOne>
        <bitOrder>BigEndian</bitOrder>
    </modbusInterfaceDescription>

* ``<modbusInterfaceSelection>``: one of:

    * TCPIP
    * TCPIP-ASCII
    * RTU-TCPIP
    * UDPIP
    * UDPIP-ASCII

* ``<modbusTcp>``: Container for the TCP-IP and UDP connection properties.
* ``<port>{{ip_port}}</port>``: The TCP/UDP IP port,
* ``<address>{{ip_address}}</address>``: The TCP/UDP IP address (v4, v6) or host name.
* ``<slaveId>``: The modbus slave-ID to be adressed.
* ``<timeout>``: Optional timeout value.

The following elements of ``<modbusInterfaceDescription>`` apply to all Modbus interface types:

* ``<firstRegisterAddressIsOne>``: ``true`` if the register addresses of the device start at 1, ``false`` if they start
  at 0.
* ``<bitOrder>``: The bit order used to convert the data between the device and the generic interface. One of:

    * BigEndian
    * ChangeDWordOrder
    * ChangeWordOrder
    * ChangeByteOrder
    * ChangeBitOrder

* ``<masterFunctionsSupportedList>``: Optional list of the Modbus function codes that a master (client) may use with
  the device, one ``<masterFunctionsSupported>`` element per function, e.g. ``ReadInputRegisters`` or
  ``WriteSingleHoldingRegister``. ``Primitives`` stands for the basic read and write functions of the addressed register
  type. If a :term:`Data Point` spans more than one register, the corresponding multiple-register functions must be
  supported as well.


.. note::

    The values in double brackets like ``{{serial_port}}`` or ``{{ip_address}}`` will be replaced by the configuration
    value with the name in brackets, in our examples ``serial_port`` and ``ip_address``. See also
    :ref:`<configurationList>`.



.. _<modbusAttributes>:

<modbusAttributes>
""""""""""""""""""

The ``<modbusAttributes>`` element is optional, and may contain following optional elements that define additional
properties of the Modbus interface. It can be defined on interface level (within ``<modbusInterface>``),
on :term:`Functional Profile` level (within ``<functionalProfileListElement>``) and on :term:`Data Point` level
(within ``<dataPointListElement>``), e.g. to define a ``<scalingFactor>`` for a single :term:`Data Point`.

.. note::

   ``<modbusAttributes>`` are not supported by the current libraries `SGrJava <https://github.com/SmartGridready/SGrJava>`_
   and `SGrPython <https://github.com/SmartGridready/SGrPython>`_


The  ``modbusAttributes`` element is as follows (all elements are optional):

.. code-block:: xml

    <modbusAttributes>
        <scalingFactor>
            <multiplicator>1</multiplicator>
            <powerof10>-1</powerof10>
        </scalingFactor>
        <pollingLatencyMs>500</pollingLatencyMs>
        <accessProtection>
            <modbusExceptionCode>IllegalFunction</modbusExceptionCode>
            <modbusExceptionCode>IllegalAddress</modbusExceptionCode>
            <isEnabled>true</isEnabled>
        </accessProtection>
        <layer6Deviation>2RegBase1000_L2H</layer6Deviation>
    </modbusAttributes>

* ``<scalingFactor>``: Converts the integer value of the device into the value of the generic interface:
  ``generic value = device value * multiplicator * 10^powerof10``. Contains ``<multiplicator>`` and ``<powerof10>``.
* ``<stepByIncrement>``: Step for increment, used to skip illegal values (for future use).
* ``<sunssf>``: SunSpec specific scale factor ``p`` (-10 … +10): ``generic value = device value * 10^p``.
* ``<pollingLatencyMs``: Defines the latency (delay between sending a request and receiving a response) of the data read
  from the :term:`Product` device.
* ``<accessProtection>``: Modbus datapoints may be protected by execptions. If this is the case, a
  datapoint may be selected as true with a range of supported exceptions. A NOT listed
  exception means no XY exception.
* ``<modbusExceptionCode``: One of:

    * IllegalFunction
    * IllegalAddress
    * IllegalDataValue
    * SlaveFailure
    * ACK
    * SlaveBusy
    * NACK
    * MemoryParityErr
    * GtwyPathErr
    * GtwyTargetErr

* ``<isEnabled>``:

    * if ``true``: the listed exceptions are enabled
    * if ``false``: the listed exceptions are disabled

* ``<layer6Deviation>``: Is used to correct non standard data representation on the application layer (layer6).
  Following settings are supported:

    * ``2RegBase1000_L2H`` : 2 registers represent a combined value. As an example a metering value shows kWh at the lower
      address and MWh at the higher address, where ``higherUnit = 1000 * lowerUnit``.
    * ``2RegBase1000_H2L`` : 2 registers represent a combined value. As an example a metering value shows MWh at the lower
      address and kWh at the higher address, where ``higherUnit = 1000 * lowerUnit``.


.. _<timeSyncBlockNotification>:

<timeSyncBlockNotification>
"""""""""""""""""""""""""""

A ``<timeSyncBlockNotification>`` defines a block of registers that can be read at once and is held in a cache.
:term:`Data Points` refer to the block with the ``<blockCacheIdentification>`` element within their
``<dataPointListElement>`` (see :ref:`<modbusDataPointConfiguration>`). Their values are then taken from the cache
until the time to live has expired.

.. code-block:: xml

    <timeSyncBlockNotification>
        <blockCacheIdentification>CurrentBlock</blockCacheIdentification>
        <firstAddress>40075</firstAddress>
        <size>6</size>
        <registerType>HoldRegister</registerType>
        <timeToLiveMs>5000</timeToLiveMs>
    </timeSyncBlockNotification>

* ``<blockCacheIdentification>``: Identification of the block, used by the :term:`Data Points` to refer to it.
* ``<firstAddress>``: Start address of the block.
* ``<size>``: Size of the block in number of registers.
* ``<registerType>``: The Modbus register type of the block, see :ref:`<modbusDataPointConfiguration>`.
* ``<timeToLiveMs>``: Cache time of the block in milliseconds.


.. _<restApiInterfaceDescription>:

<restApiInterfaceDescription>
"""""""""""""""""""""""""""""

The ``<restApiInterfaceDescription>`` element is structured as follows:

.. code-block:: xml

      <restApiInterfaceDescription>
        <restApiInterfaceSelection>URI</restApiInterfaceSelection>
        <restApiUri>{{baseUri}}</restApiUri>
        <restApiAuthenticationMethod>BearerSecurityScheme</restApiAuthenticationMethod>
        <restApiBearer>
            <restApiServiceCall>
                ...
            </restApiServiceCall>
        </restApiBearer>
      </restApiInterfaceDescription>

* ``<restApiInterfaceSelection>``: Selects the type of the addressing used for the communication. The address type
    is expected suit the address given within the element ``<restApiUri>`` One of:

    * TCPV4
    * TCPV6
    * URI

* ``<restApiUri>``: the base URI use to connect to the web service. This value must be common for all :term:"Data Points"
  listed within the element :ref:`<functionalProfileList>`. Specific endpoint addresses can be configured as path relative
  to the URI given in ``restApiUri``
* ``restApiAuthenticationMethod`` the authentication method used to connect to the server. See
  :ref:`rest_api_authentication_methods`.
* ``<restApiBearer>``: container for the web service call to authenticate and get the bearer token. The received bearer token
  is then added to the http header for each subsequent WEB service call to read :term:`Data Points`.
  See :ref:`<restApiServiceCall>` for details.
* ``<restApiServiceCall>``: defines the web service call to get the bearer token. See :ref:`<restApiServiceCall>`.
* ``<restApiBasic>``: username and password for basic authentication. See :ref:`<restApiBasic>`.
* ``<restApiVerifyCertificate>``: optional. If ``true``, the server certificate is verified for HTTPS connections. If
  ``false``, the server certificate is not verified. Can be a configuration value, e.g. ``{{verify_certificate}}``.


.. _rest_api_authentication_methods:

REST API Authentication Methods
"""""""""""""""""""""""""""""""

The ``<restApiAuthenticationMethod>`` element defines the authentication method used for the web service calls.
One of:

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Authentication method
      - Description
    * - NoSecurityScheme
      - No authentication needed.
    * - BearerSecurityScheme
      - Authentication with a bearer token in the HTTP header ``Authorization: Bearer <token>``. The token is
        requested with the service call defined in ``<restApiBearer>``, see :ref:`<restApiBearer>`.
    * - ApiKeySecurityScheme
      - Authentication with an API key, as often used by cloud services. Add the API key to the HTTP header of each
        data point service call, see the note in :ref:`<restApiServiceCall>`.
    * - BasicSecurityScheme
      - Authentication with username and password in the HTTP header
        ``Authorization: Basic base64(username:password)``, see :ref:`<restApiBasic>`.
    * - DigestSecurityScheme
      - Uses a hash instead of plain text to exchange credentials such as passwords. Reserved for future use.
    * - PskSecurityScheme
      - Uses pre-shared keys (PSK) to secure the communication between the two partners, as used by some IoT
        devices. Reserved for future use.
    * - OAuth2SecurityScheme
      - Authorization framework that allows third-party applications to get limited access to a user's resources
        without exposing the user's credentials. Reserved for future use.
    * - HawkSecurityScheme
      - Uses a security token/signature within the HTTP header, e.g.
        ``Authorization: Hawk id="dh37fgj492je", ts="1353832234", nonce="j4h3g2", mac="bhCQXTVyfj5cmA9uKkPFx1zeOXM="``.
        Reserved for future use.
    * - AwsSignatureSecurityScheme
      - AWS Signature for authenticating requests to AWS services. Add the authentication header to each data point
        service call, see the note in :ref:`<restApiServiceCall>`.

.. note::

    The authentication of the other interfaces is defined differently: Messaging interfaces use the
    ``<messageBrokerAuthentication>`` element (see :ref:`<messagingInterfaceDescription>`). Modbus interfaces
    have no authentication.


.. _<restApiBearer>:

<restApiBearer>
"""""""""""""""

The ``<restApiBearer>`` element specifies the web service call needed to get a bearer token when the authentication
scheme ``AuhtenticationSchemeBearer`` is required.

The SGr libraries SGrJava <https://github.com/SmartGridready/SGrJava>`_
and `SGrPython <https://github.com/SmartGridready/SGrPython>`_ extract the bearer token according the rules defined
in the ``<restApiServiceCall`` and store it in memory. The token is then automatically added to the https heaser
as ``Authorization: Bearer <token>`` for all subsequent web service calls that communicate with the :term:`Product`
device.

For a detailed description of the ``<restApiServiceCall>`` see :ref:`<restApiServiceCall>`.

The following example shows a ``<restApiServiceCall>`` definition that provides login data in the request body and
extracts the bearer token named 'accessToken' from the response body using a JMESPath expression:

.. code-block:: xml

    <restApiAuthenticationMethod>BearerSecurityScheme</restApiAuthenticationMethod>
    <restApiBearer>
      <restApiServiceCall>
        <requestHeader>
          <header>
            <headerName>Accept</headerName>
            <value>application/json</value>
          </header>
          <header>
            <headerName>Content-Type</headerName>
            <value>application/json</value>
          </header>
        </requestHeader>
        <requestMethod>POST</requestMethod>
        <requestPath>/authentication</requestPath>
        <requestBody>{"strategy": "local", "email": "{{username}}", "password": "{{password}}"}</requestBody>
        <responseQuery>
          <queryType>JMESPathExpression</queryType>
          <query>accessToken</query>
        </responseQuery>
      </restApiServiceCall>
    </restApiBearer>

.. note::

    For a complete description of all elements used above see :ref:`<restApiServiceCall>`.

.. note::

    Here is a description of the most important elements regarding the :ref:`<restApiServiceCall>` within the
    :ref:`<restApiBearer>` definition:

    * ``<requestBody>`` defines the request body to be sent in the web service request. Note {{username}} and {{password}}
      parameters within the double brackets. Username and password are provided as configuration parameters.
      See also :ref:`<configurationList>`.

    * ``<responseQuery>`` defines the JMESPath query to extract the bearer token from the http response body, named ``accessToken``.
      The response body could be something like:

      .. code-block:: json

        {
            "userID" : "JohnDoe",
            "tokenExpiry" : "2025-04-24T02:35:00Z",
            "accessToken" : "VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wZWQgb3ZlciB0aGUgeWVsbG93IGJveC4="
        }



.. _<restApiBasic>:

<restApiBasic>
""""""""""""""

Within the :ref:`<restApiBasic>` element you can define basic authentication used for each service call used to read or
write data for a :term:`Data Point`.

The SGr libraries SGrJava <https://github.com/SmartGridready/SGrJava>`_
and `SGrPython <https://github.com/SmartGridready/SGrPython>`_ build automatically a base 64 encoded authorization header
``Authorization: Basic base64( "user:password")`` the is used in all service calls the access a :term:`Data Point`.

Example for a :ref:`<restApiBasic>` element:

.. code-block:: xml

    <restApiAuthenticationMethod>BasicSecurityScheme</restApiAuthenticationMethod>
    <restApiBasic>
      <restBasicUsername>{{username}}</restBasicUsername>
      <restBasicPassword>{{password}}</restBasicPassword>
    </restApiBasic>


.. note::

    ``{{username}}`` and ``{{password}}`` are placeholder values and are intednded to be replaced by the correct value
    when loading and initializing the :term:`Communication Handler` libraries. See :ref:`<configurationList>`


.. _<restApiServiceCall>:

<restApiServiceCall>
""""""""""""""""""""

The ``<restApiServiceCall`` is used to define the web service call needed to read from a :term:`Data Point` or write
to a :term:`Data Point`. It is further used to communicate with authentication web services for example to get a
a bearer token for further authentication (see :ref:`<restApiBearer>`).

An example for a ``restApiService`` call looks as follows:

.. code-block:: xml

    <restApiServiceCall>
      <requestHeader>
        <header>
          <headerName>Accept</headerName>
          <value>application/json</value>
        </header>
      </requestHeader>
      <requestMethod>GET</requestMethod>
      <requestPath>/digitaltwins?sensor_id={{sensor_id}}</requestPath>
      <responseQuery>
        <queryType>JMESPathExpression</queryType>
        <query>sum([[0].ten_sec.p_l1,[0].ten_sec.p_l2,[0].ten_sec.p_l3])</query>
      </responseQuery>
    </restApiServiceCall>

* ``<requestHeader>`` : contains a list of ``<header>`` elements that define the http-header added to the
  http request.
* ``<header>`` : represents one http-header entry consisting of a ``<headerName>`` / ``<headerValue`` pair.
* ``<requestMethod>`` the request http-method to be used. One of:

  * GET
  * POST
  * PUT
  * DELETE
  * PATCH
* ``<requestPath>`` : determines the path used to access the web service endpoint. The path is concatenated
  with the base path given by the ``restApiUri`` within the ``<restApiInterfaceDescription>`` (see
  :ref:`<restApiInterfaceDescription>`).
* ``<requestQuery>`` : optional list of ``<parameter>`` elements, each with a ``<name>`` and a ``<value>``, that are
  added to the URL as query parameters. See :ref:`dynamic_request_parameters` for an example.
* ``<requestForm>`` : optional list of ``<parameter>`` elements, each with a ``<name>`` and a ``<value>``, that are
  sent as form parameters in the request body.
* ``<requestBody>`` : optional text template for the request body.
* ``<responseQuery>`` : is the container for the query parameters that extract the result value from the
  webservice response body.
* ``<queryType>`` : determines the type of the query language. It is one of the following:

  * JMESPathExpression : uses JMESPath to extract a value from a JSON response. See also `JMESPath <https://jmespath.org/>`_.
  * XPathExpression : uses XPAth to extract the a value from a XML response. See also `XPath <https://en.wikipedia.org/wiki/XPath>`_.
  * RegularExpression : uses a regular expression to extract the value from a textual response: See also `Regular Expression <https://en.wikipedia.org/wiki/Regular_expression>`_.
  * JMESPathMapping : used to map and restructure JSON response to another JSON representation: Details see
    :ref:`jmes_path_mapping` for details.
  * ``<query>`` : contains the query expression in the query language given by ``<queryType>``. The example above shows a
    JMESPath expression that calulates the sum of three values given by the response.

.. note::

    If you need an API key for web service authentication you can add the API key directly to the ``<requestHeader>``
    element as a configuration value. For example with the authentication method ``<restApiAuthenticationMethod>``
    ``ApiKeySecurityScheme`` you can add:

    .. code-block:: xml

       <header>
          <headerName>x-api-key</headerName>
          <value>AbCdEfGhIjKlMnOpQrStUvWxYz123456</value>
       </header>




.. _<messagingInterfaceDescription>:

<messagingInterfaceDescription>
"""""""""""""""""""""""""""""""

The ``<messagingInterfaceDescription>`` is structured as follows:

.. code-block:: xml

    <messagingInterface>
      <messagingInterfaceDescription>
        <platform>MQTT5</platform>
        <messageBrokerList>
          <messageBrokerListElement>
            <host>{{broker_host}}</host>
            <port>{{broker_port}}</port>
            <tls>{{broker_tls}}</tls>
            <tlsVerifyCertificate>{{broker_tls_verify}}</tlsVerifyCertificate>
          </messageBrokerListElement>
        </messageBrokerList>
        <messageBrokerAuthentication>
          <basicAuthentication>
            <username>{{broker_username}}</username>
            <password>{{broker_password}}</password>
          </basicAuthentication>
        </messageBrokerAuthentication>
      </messagingInterfaceDescription>
    </messagingInterface>


* ``<messagingInterface>`` : container for the messaging interface configuration.
* ``<platform>`` : the messaging platform used. One of:

    * MQTT5 is supported by the current libraries `SGrJava <https://github.com/SmartGridready/SGrJava>`_
      and `SGrPython <https://github.com/SmartGridready/SGrPython>`_
    * Kafka not supported by the current libraries `SGrJava <https://github.com/SmartGridready/SGrJava>`_
      and `SGrPython <https://github.com/SmartGridready/SGrPython>`_

* ``<messageBrokerList>`` : a list of message `<messageBrokerListElements>`. Each element contains a list of
  message broker service connections.
* ``<host>`` : the host name or IP address of the message broker
* ``<port>`` : the listening port of the message broker
* ``<tls>`` : if `true` SSL/TLS is used to secure the connection. Default is `false`.
* ``<tlsVerifyCertificate>`` : If `true` the server certificate is verified on the client side. If `false` the
  server certificate is ignored.
* ``<clientId>`` : optional client identifier used to connect to the message broker.
* ``<messageBrokerAuthentication>`` : optional container for the message broker authentication parameters. If it is
  omitted, no authentication is used. It contains one of:

  * ``<basicAuthentication>`` : uses username and password for authentication.
  * ``<clientCertificateAuthentication>`` : uses a SSL/TLS client certificate for authentication. Not supported by the
    current :term:`Communication Handler` libraries yet (see Notebelow).

    The structure is as follows:

    .. code-block:: xml

        <clientCertificateAuthentication>
            <keystorePath>{{key_store_path}}</keystorePath>
            <keystorePassword>{{key_store_password}}</keystorePassword>
            <truststorePath>{{trust_store_path}}</truststorePath>
            <truststorePassword>{{trust_store_password}}</truststorePassword>
          </clientCertificateAuthentication>


    * ``<keyStorePath>`` : the path to the keystore file where the the client private key and certificate is stored.
    * ``<keyStorePassword>`` : password to access the keystore
    * ``<trustStorePath>`` : the path to the truststore where the trusted root/intermediate certificates reside to verify the
      server certificate.
    * ``<trustStorePassword>`` : password to access the truststore


.. note::

    The ``<clientCertificateAuthentication>`` is currently not supported by the `SGrJava <https://github.com/SmartGridready/SGrJava>`_
    and `SGrPython <https://github.com/SmartGridready/SGrPython>`_ libraries.



.. _<contactInterface>:

<contactInterface>
""""""""""""""""""

The ``<contactInterface>`` describes a :term:`Product` that is controlled through electrical contacts. Usually,
an :term:`EID` with a contact interface is only used for documentation, as a :term:`Communicator` cannot access the
contacts through the :term:`Communication Handler` libraries.

.. code-block:: xml

    <interfaceList>
        <contactInterface>
            <contactInterfaceDescription>
                <numberOfContacts>2</numberOfContacts>
                <contactStabilisationTimeMs>1000</contactStabilisationTimeMs>
            </contactInterfaceDescription>
            <functionalProfileList>
                ...
            </functionalProfileList>
        </contactInterface>
    </interfaceList>

* ``<numberOfContacts>`` : the number of contacts.
* ``<contactStabilisationTimeMs>`` : time in milliseconds until a contact has reached a stable state after switching.

The :term:`Data Points` of a contact interface have no interface specific configuration.


.. _<genericInterface>:

<genericInterface>
""""""""""""""""""

The ``<genericInterface>`` describes a :term:`Product` without a specified transport service. It contains only the
``<functionalProfileList>``, and its :term:`Data Points` have no interface specific configuration.

.. code-block:: xml

    <interfaceList>
        <genericInterface>
            <functionalProfileList>
                ...
            </functionalProfileList>
        </genericInterface>
    </interfaceList>


.. _<functionalProfileList>:

<functionalProfileList>
"""""""""""""""""""""""

The ``<functionalProfileList>`` lists all :term:`Functional Profiles` that are supported by the :term:`Product` device
through the interface that contains the ``<functionalProfileList>`` (remind the structure, see :ref:`<interfaceList>` ).

The ``<functionalProfileList>`` is structured as follows:

.. code-block:: xml

    <functionalProfileList>
        <functionalProfileListElement>
          <functionalProfile>
            ...
          </functionalProfile>
          <dataPointList>
            <dataPointListElement>
                ...
            </dataPointListElement>
          </dataPointList>
        </functionalProfileListElement>
    </functionalProfileList>

* ``<functionalProfileListElement>`` : container for one :term:`Functional Profile` and a list of :term:`Data Points`
  supported by the :term:`Functional Profile`.
* ``<functionalProfile>`` : contains the identifaction and general description of the :term:`Functional Profile`. For
  details see :ref:`<functionalProfile>`.
* ``<dataPointList>`` : container for all :term:`Data Points` ( :ref:`<dataPointListElement>` ) supported by this :term:`Functional Profile`.


.. _eid_generic_attributes:

<genericAttributeList>
""""""""""""""""""""""

Generic attributes describe static characteristics of the :term:`Product` (see :ref:`generic_attributes` for the
available attributes and their inheritance rules). In the :term:`EID`, an optional ``<genericAttributeList>`` can be
defined on three levels:

* Device level: as child of the root element, after the ``<configurationList>``.
* :term:`Functional Profile` level: within the ``<functionalProfileListElement>``, after the ``<functionalProfile>``.
* :term:`Data Point` level: within the ``<dataPointListElement>``, after the ``<dataPoint>``.

Each ``<genericAttributeListElement>`` contains the ``<name>`` of the generic attribute and either

* a ``<dataType>``, a ``<value>`` and a ``<unit>``, or
* a nested ``<genericAttributeList>`` for generic attributes with several values, such as ``SmoothTransition``.

Example:

.. code-block:: xml

    <functionalProfileListElement>
        <functionalProfile> ... </functionalProfile>
        <genericAttributeList>
            <genericAttributeListElement>
                <name>SmoothTransition</name>
                <genericAttributeList>
                    <genericAttributeListElement>
                        <name>window</name>
                        <dataType><float32/></dataType>
                        <value>100</value>
                        <unit>SECONDS</unit>
                    </genericAttributeListElement>
                    ...
                </genericAttributeList>
            </genericAttributeListElement>
        </genericAttributeList>
        <dataPointList> ... </dataPointList>
    </functionalProfileListElement>


.. _<functionalProfile>:

<functionalProfile>
"""""""""""""""""""

The ``<functionalProfile>`` element contains the identification, the properties and the general description of the
:term:`Functional Profile`. The available :term:`Functional Profiles` are defined within the
`SmartGridready library <https://library.smartgridready.ch/FunctionalProfileTemplate>`_ . For a detailed documentation
of the :term:`Functional Profile` concept see :ref:`functional-profiles` .

The ``<functionalProfile>`` element structure is independent of the interface type (Modbus, REST, Messaging):

.. code-block:: xml

     <functionalProfile>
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
        <legibleDescription>
          <textElement>
            <![CDATA[
                ... valid html description of the functional profile in German ...
            ]]>
          </textElement>
          <language>de</language>
        </legibleDescription>
        <legibleDescription>
          <textElement>
            <![CDATA[
                ... valid html description of the functional profile in English ...
            ]]>
          </textElement>
          <language>en</language>
        </legibleDescription>
      </functionalProfile>


* ``<functionalProfileName>`` : Name of the functional profile.

  The name can be arbitrary but it should be chosen such that the functionality of the :term:`Functional Profile` is
  easy recognizable:

  If you have only one :term:`Functional Profile` with the same ``<functionalProfileType>`` within your device then it
  is recommended to use the ``<functionalProfileType>`` as ``<functionalProfileName``. If you have several
  :term:`Functional Profiles` of the same ``<functionalProfileType`` within your device you could use
  ``functionalProfilName`` 's as follows: `ActivePowerAC_1`, `ActivePowerAC_2` ...
* ``<functionalProfileIdentification>`` : Container for the :term:`Functional Profile` identification values:
    ``<specificationOwnerIdentification>``, ``<functionalProfileCategory>``, ``<functionalProfileType`` and
    ``<levelOfOperation>``
* ``<specificationOwnerIdentification>`` : This number identifies the organization that owns the specification. The number
  ``0`` is reserved for the specification owned by SmartGridready, any other company will receive a number by the
  SmartGridready 'Deklarationsstelle'.
* ``<functionalProfileCategory>`` : Provides the categorisatation of the :term:`Functional Profile`. To determine the
  appropriate value see :ref:`functional_profile_category`.
* ``<functionalProfileType>`` : Defines the :term:`Functional Profile` type. To determine the appropriate type see
  :ref:`functional_profile_type`.
* ``<levelOfOperation>`` : Defines the level of operation for this :term:`Functional Profile`. See :ref:`level_of_operation`
  for a detailed description of the operation level.
* ``<versionNumber>`` : Container for the version number elements that define the :term:`Functional Profile` version.
  ``<primaryVersion>``, ``<secondaryVersion>`` and ``<subReleaseVersionNumber>`` are according the version
  number definition :ref:`version_number`.
* ``<legibleDescription>`` Contains a list of :term:`Functional Profile` descriptions, translated to different languages.
* ``<textElement>`` : Is a XML ``<![CDATA[ ... ]]>`` block that must contain valid HTML. The HTML description is
  rendered when displaying the :term:`Product` device :term:`EID` within the `SmartGridready Product Library <https://library.smartgridready.ch/Device>`_
  Example: see `Clemap Energy Monitor Cloud <https://library.smartgridready.ch/SGr_00_0018_CLEMAP_EnergyMonitor_RestAPICloud_V1.1.xml?viewDevice>`_.
* ``<language>`` : The language of the description text, on of: `en`, `de`, `fr`, `it`.


.. _<dataPointListElement>:

<dataPointListElement>
""""""""""""""""""""""

The ``<dataPointListElement>`` describes one :term:`Data Point` of a :term:`Functional Profile`.
The ``<dataPointListElement>`` consists of two parts:

* A generic part within the ``<dataPoint>`` element that describes the properties of the :term:`Data Point` towards
  the generic interface.
* A interface specific part that describes the properties of the :term:`Data Point` towards the device specific interface.
  Depending on the type of the interface this element is of the type:

  * ``<modbusDataPointConfiguration>`` :  see :ref:`<modbusDataPointConfiguration>`
  * ``<restApiDataPointConfiguration>`` : see :ref:`<restApiDataPointConfiguration>`
  * ``<messagingDataPointConfiguration>`` : see :ref:`<messagingDataPointConfiguration>`

.. code-block:: xml

    <dataPointListElement>
        <dataPoint>
            <dataPointName>ActivePowerACtot</dataPointName>
            <dataDirection>R</dataDirection>
            <dataType><float64 /></dataType>
            <unit>KILOWATTS</unit>
            <legibleDescription>
              <textElement>Erfassung der gesamten Wirkleistung</textElement>
              <language>de</language>
            </legibleDescription>
            <legibleDescription>
              <textElement>Total active power measurement</textElement>
              <language>en</language>
            </legibleDescription>
        </dataPoint>
        <!-- begin one of: -->
        <modbusDataPointConfiguration> ... </modbusDataPointConfiguration>
        <restApiDataPointConfiguration> ... </restApiDataPointConfiguration>
        <messagingDataPointConfiguration> ... </messagingDataPointConfiguration>
        <!-- end one of: -->
    </dataPointListElement>

* ``<dataPoint>`` : container for the :term:`Data Point` description towards the generic interface.
* ``<dataPointName`` : the name of the :term:`Data Point`. The the :term:`Data Point` can be accessed by the
  generic API using this name. Example: ``meterDevice.getVal( [functionalProfileName], [dataPointName] )``
* ``<dataDirection>`` : describes how the :term:`Data Point` can be accessed:

    * ``R`` : read
    * ``W`` : write
    * ``RW`` : read and write
    * ``RWP`` : read and write persistent
    * ``C`` : constant value, see :ref:`constant_data_points`

* ``<dataType>`` : the data type of the :term:`Data Point` 's value. For a list of supported data types
  see :ref:`<dataType>`.
* ``<unit>`` : the unit of the the :term:`Data Point` value
* ``<legibleDescription>`` : multi language text describing the :term:`Data Point`.

Following additional elements are valid withing the ``<dataPoint>`` element:

* ``<value>`` : the constant value of the :term:`Data Point`. Required if ``<dataDirection>`` is ``C``, see
  :ref:`constant_data_points`.

* ``<arrayLength>`` : if the :term:`Data Point` provides an array of values, this element defines its size:

    * If the element is omitted, the :term:`Data Point` provides a single value.
    * If the element is present, the following rules apply (as of August 2026):

        * A value of zero or greater represents an array of fixed size.
        * A value less than zero represents an array of variable size.

* ``<minimumValue`` : the minimum value allowed for this :term:`Data Point`
* ``<maximumValue`` : the maximum value allowed for this :term:`Data Point`
* ``<unitConversionMultiplicator>`` : allows the conversion of the value if the value unit sent from the device does
  not match the unit required by the generic interface. Example: device sends Watts and the generic interface reports
  kWatts or HP. Another Example could be temperature in degrees F vs degrees C.
* ``<parameterList`` : describes the dynamic parameters needed to query the the data point. This is mainly used
  within REST API's that need dynamic parameters to read a value from a service endpoint. Example: reading tariffs
  from a :term:`DSO` need a ``periodFrom`` and a ``periodTo`` parameter to define time period of interest.
  See :ref:`dynamic_request_parameters` for further details.
* ``<alternativeNames>`` : used to support different ontology used by different standards like EEBUS, IEC6850,
  SAREF4ENER etc. See :ref:`alternative_names`.

The :term:`Data Points` of a :term:`Functional Profile` within the :term:`EID` must match the :term:`Data Points` of the
published :term:`Functional Profile` (see :ref:`matching rules <functional_profile_matching>`):

* All mandatory :term:`Data Points` of the :term:`Functional Profile` must be present.
* Sub :term:`Data Points` (see :ref:`sub_data_points`) are handled in the same way as any other :term:`Data Point`.
  However, a sub :term:`Data Point` may only be used if its main :term:`Data Point` is used as well.

.. _constant_data_points:

Constant Data Points
....................

A :term:`Product` can implement a :term:`Data Point` of a :term:`Functional Profile` with a constant value if the value
is fixed in the :term:`Product`. Such a :term:`Data Point` uses the data direction ``C``, and its value must be defined
in the ``<value>`` element. The example below implements a sub data point of the EVSE ``EMS_Current_Limit``
:term:`Functional Profile` as a constant (see :ref:`evse`):

.. code-block:: xml

    <dataPoint>
        <dataPointName>EMSCurrentLimit.SmoothTransition_Window</dataPointName>
        <dataDirection>C</dataDirection>
        <dataType><float32 /></dataType>
        <value>0</value>
        <unit>SECONDS</unit>
    </dataPoint>


.. _<modbusDataPointConfiguration>:

<modbusDataPointConfiguration>
""""""""""""""""""""""""""""""

The ``<modbusDataPointConfiguration>`` element describes the properties needed to access the :term:`Data Point` wihtin
Modbus device. The properties allow setting up the Modbus read or write command for the :term:`Data Point`.

.. code-block:: xml

    <modbusDataPointConfiguration>
        <modbusDataType>
            <float32 />
        </modbusDataType>
        <address>20494</address>
        <registerType>HoldRegister</registerType>
        <numberOfRegisters>2</numberOfRegisters>
    </modbusDataPointConfiguration>

Since specification 2.3 Modbus supports separate register addresses for read-write data points:

.. code-block:: xml

    <modbusDataPointConfiguration>
        <modbusDataType>
            <float32 />
        </modbusDataType>
        <readAddress>20494</readAddress>
        <writeAddress>20208</writeAddress>
        <readRegisterType>InputRegister</readRegisterType>
        <writeRegisterType>HoldRegister</writeRegisterType>
        <numberOfRegisters>2</numberOfRegisters>
    </modbusDataPointConfiguration>

* ``<modbusDataType>`` : defines the data type representation of the :term:`Data Point` value received via Modbus

    .. table::

        ========== =============================
        type       description
        ========== =============================
        boolean     a boolean value
        int8        8 bit signed integer
        int16       16 bit signed integer
        int32       32 bit signed integer
        int64       64 bit signed integer
        int8U       8 bit unsigned integer
        int16U      16 bit unsigned integer
        int32U      32 bit unsigned integer
        int64U      64 bit unsigned integer
        float32     32 bit floating point number (float)
        float64     64 bit floating pount number (double)
        dateTime    date/time format device specific
        string      ASCII string
        enum        enumerated values, mapping generic-device is defined in the data point configuration
        bitmap      bitmap values, mapping generic-device is defined in the data point configuration
        ========== =============================


* ``<address>`` : this is the Modbus address to read or write the :term:`Data Point` on the device.
* ``<readAddress>`` : this is the Modbus address to read the :term:`Data Point` on the device.
* ``<writeAddress>`` : this is the Modbus address to write the :term:`Data Point` on the device.
* ``<bitRank>`` : Only used with `DiscreteInput` and `Coil` registers to determine the bit address.
   The bit rank is used to define a bit address for coils and discreteInput (bitAddress = addr x 16 + bitRank),
   minValue = 0, maxValue = 15.
* ``<registerType>`` : the type of the Modbus register (also applies to ``<readRegisterType>`` and ``<writeRegisterType>``). One of:

    * Coil
    * DiscreteInput
    * InputRegister
    * HoldRegister

* ``<numberOfRegisters>`` : the number of registers to read (simultaneously) to get the value.

For the ``boolean`` data type, the optional child elements ``<trueValue>`` and ``<falseValue>`` define the register
values that represent ``true`` and ``false``.

In addition to the ``<modbusDataPointConfiguration>``, the ``<dataPointListElement>`` of a Modbus :term:`Data Point`
can contain:

* ``<blockCacheIdentification>`` : refers to a ``<timeSyncBlockNotification>``. The value of the :term:`Data Point` is
  read as part of this block and cached. See :ref:`<timeSyncBlockNotification>`.
* ``<modbusAttributes>`` : Modbus attributes that apply to this :term:`Data Point` only. See :ref:`<modbusAttributes>`.

.. code-block:: xml

    <dataPointListElement>
        <dataPoint> ... </dataPoint>
        <modbusDataPointConfiguration> ... </modbusDataPointConfiguration>
        <blockCacheIdentification>CurrentBlock</blockCacheIdentification>
        <modbusAttributes>
            <scalingFactor>
                <multiplicator>1</multiplicator>
                <powerof10>-1</powerof10>
            </scalingFactor>
        </modbusAttributes>
    </dataPointListElement>


.. _<restApiDataPointConfiguration>:

<restApiDataPointConfiguration>
"""""""""""""""""""""""""""""""

The ``<restApiDataPointConfiguration>`` defines the REST API service calls to read and write a :term:`Data Point`.
The ``<restApiDataPointConfiguration>`` allows the following element arrangements:


* Separate read and write ServiceCall elements to access the :term:`Data Point`. Either of them can be omitted for a
  read-only or write-only :term:`Data Point`.

    .. code-block:: xml

        <restApiDataPointConfiguration>
            <dataType>...</dataType>
            <restApiReadServiceCall>
                ... Service Call definition for reading ...
            </restApiReadServiceCall>
            <restApiWriteServiceCall>
                ... Service Call definition for writing ...
            </restApiWriteServiceCall>
        </restApiDataPointConfiguration>

* Deprecated formulation for a read or write only :term:`Data Point`

    .. code-block:: xml

        <restApiDataPointConfiguration>
            <dataType>...</dataType>
            <restApiServiceCall>
                ... ServiceCall definition for either reading or writing  ...
            </restApiServiceCall>
        </restApiDataPointConfiguration>

Example ``<restApiDataPointConfiguration>``:

.. code-block:: xml

    <restApiDataPointConfiguration>
        <dataType>JSON_number</dataType>
        <restApiReadServiceCall>
          <requestHeader>
            <header>
              <headerName>Accept</headerName>
              <value>application/json</value>
            </header>
            <header>
              <headerName>Authorization</headerName>
              <value>ApiKey {{api_key}}</value>
            </header>
          </requestHeader>
          <requestMethod>GET</requestMethod>
          <requestPath>/v1/flex_management/setting</requestPath>
          <responseQuery>
            <queryType>JMESPathExpression</queryType>
            <query>CurrentLimit</query>
          </responseQuery>
        </restApiReadServiceCall>
        <restApiWriteServiceCall>
          <requestHeader>
            <header>
              <headerName>Accept</headerName>
              <value>application/json</value>
            </header>
            <header>
              <headerName>Content-Type</headerName>
              <value>application/json</value>
            </header>
          </requestHeader>
          <requestMethod>POST</requestMethod>
          <requestPath>/v1/flex_management/setting</requestPath>
          <requestBody>{"CurrentLimit":[[value]]}</requestBody>
        </restApiWriteServiceCall>
    </restApiDataPointConfiguration>

* ``<dataType>`` : the JSON data type of the data point represented towards the generic interface. One of:

    .. table::

        ============ =====================
        data type    description
        ============ =====================
        null         no data type defined
        JSON_number  primitive number
        JSON_string  simple string
        JSON_boolean true / false
        JSON_object  an arbitrary structured JSON object
        JSON_array   an array of similar JSON objects or primitive values
        ============ =====================

* ``<restApiReadServiceCall>`` : service call definition to read the :term:`Data Point`
* ``<restApiWriteServiceCall>`` : service call definition to write the the :term:`Data Point`
* ``<requestHeader>`` : container for HTTP header key/value pairs to add to the request header.
  The example above will add the following lines to the HTTP header:

  .. code-block:: text

        Accept: application/json
        Authorization: ApiKey {{api_key}}

        where {{api_key}} is a placeholder value that is replaced by the correct configuration value during device
        instantiation when loading the :term:`Product Description File` XML. See also :ref:`<configurationList>`.

* ``<requestMethod>`` : the HTTP method used for the call, GET, PUT, POST, PATCH ...
* ``<requestPath>`` : the request path after the base ``<restApiUri>`` element, as defined in the interface description.
  See: :ref:`<restApiInterfaceDescription>` . The path can also contain configuration values using curly brackets
  as ``{{someVal}}`` (see :ref:`<configurationList>`) or dynamic parameter values in square brackets
  as ``[[someVal]]`` (see :ref:`dynamic_request_parameters`).
* ``<requestBody>`` : Defines the text template for the request body. This can be any text and may also contain
  placeholders for configuration values (see :ref:`<configurationList>` and dynamic parameter values
  (see :ref:`dynamic_request_parameters`).
* ``<responseQuery>`` : Defines the query to extract the :term:`Data Point` value from the HTTP response.
* ``<queryType>`` : Defines the query language/type used for value extraction. See `data_query_expressions`_
* ``<query>`` : An query expression in the language defined by ``queryType``.

.. note::

    If no ``<responseQuery>`` is defined, the HTTP response is transferred to the generic interface as is.

In addition the ``restApiReadServiceCall`` supports the ``valueMapping`` element. This element allows the mapping
of received values to values as required by the generic interface:

Example:

.. code-block:: xml

     <valueMapping>
        <mapping>
          <genericValue>false</genericValue>
          <deviceValue>off</deviceValue>
        </mapping>
        <mapping>
          <genericValue>true</genericValue>
          <deviceValue>on</deviceValue>
        </mapping>
     </valueMapping>



.. _<messagingDataPointConfiguration>:

<messagingDataPointConfiguration>
"""""""""""""""""""""""""""""""""

The ``<messagingDataPointConfiguration>`` element describes the messages needed to send commands to, or receive data from
a messaging device.

Example ``<messagingDataPointConfiguration>``:

.. code-block:: xml

        <messagingDataPointConfiguration>
            <messagingDataType>
                <number />
            </messagingDataType>
            <readCmdMessage>
                <topic>command</topic>
                <template>status_read</template>

                ... optional data mapping from generic to device : one of <templateQuery> or <valueMapping> ...

                ... optional data mapping from device to generic : one of <responseQuery> or <valueMapping> ...

            </readCmdMessage>
            <writeCmdMessage>
                <topic>command</topic>
                <template>status_update</template>

                ... optional data mapping from generic to device: one of <templateQuery> or <valueMapping> ...

            </writeCmdMessage>
            <inMessage>
                <topic>{{topic_prefix}}/status/switch:1</topic>
                <responseQuery>
                    <queryType>JMESPathExpression</queryType>
                    <query>apower</query>
                </responseQuery>
            </inMessage>
        </messagingDataPointConfiguration>


* ``<messagingDataType>`` : Data type of the message

    .. table::

        ============== =====================
        data type      description
        ============== =====================
        number         any numerical value
        string         a simple string
        JSON_array     an array of JSON objects
        JSON_object    a single JSON object
        ============== =====================

* ``<writeCmdMessage>``   : Message definition to write a value to the device.
* ``<readCmdMessage>``    : Message to trigger the device to send a message with a :term:`Data Point` value. The response message containing the :term:`Data Point` value is then received by the ``<inMessage>`` subscription.
* ``<inMessage>``         : Message definition to receive a :term:`Data Point` value.
* ``<topic>`` : The topic to send a message to (``<readCmdMessage>``, ``<writeCmdMessage>``) or subscribe to (``<inMessage>``).
* ``<template>`` : Defines the message template for the message to be sent (``<readCmdMessage>``, ``<writeCmdMessage>``).
  The template of a ``<writeCmdMessage>`` must contain the placeholder ``[[value]]``, which is replaced with the value
  written to the device.
* ... optional data mapping: Supported by ``<readCmdMessage>``, ``<writeCmdMessage>``. Allows data mapping from the generic to the device specific interface. For a detailed description see the blue boxes below.
* ``<filter>`` : Optional filter of the ``<inMessage>``. Only messages that pass the filter are accepted. See
  :ref:`message_filter`.
* ``<responseQuery>`` : Defines the query to retrieve the :term:`Data Point` value from the incoming message.
* ``<queryType>`` : The type of the query
* ``<query>`` : The query expression in the query language as defined by the ``<queryType>``

.. admonition:: Data mapping with ``<readCmdMessage>`` using ``<templateQuery>``

    A JSON value provided by the generic interface:

    .. code-block:: json

        {
            "sensorId"  : 20
        }

    A JSON value to be sent to the device:

    .. code-block:: json

        {
            "operation" : "read",
            "sensorNumber" : 20
        }

    The ``<readCmdMessage>`` in the :term:`EID` then looks as follows.

    .. code-block:: xml

        <readCmdMessage>
            <topic>command</topic>
            <template>{ "operation": "read", "sensorNumber" : [[value]] }</template>
            <templateQuery>
                <queryType>JMESPathExpression</queryType>
                <query>sensorId</query>
            </templateQuery>
        </readCmdMessage>


.. admonition:: Data mapping with ``<writeCmdMessage>`` using ``<valueMapping>``

    Settings provided by the generic interface: ``true`` ``false``

    Values accepted by the device: ``{ "digitalOut" : "on" }`` |  ``{ "digitalOut" : "off" }``

    The ``<writeCmdMessage>`` in the :term:`EID` then looks as follows.

    .. code-block:: xml

        <writeCmdMessage>
            <topic>command</topic>
            <template>{ "digitalOut": "[[value]]" }</template>
            <valueMapping>
                <mapping>
                    <genericValue>true</genericValue>
                    <deviceValue>on</deviceValue>
                </mapping>
                <mapping>
                    <genericValue>false</genericValue>
                    <deviceValue>off</deviceValue>
                </mapping>
            </valueMapping>
        </writeCmdMessage>



.. _messaging_data_point_patterns:

Messaging Data Point Patterns
.............................

The generic API supports the following functions for messaging :term:`Data Points`:

* ``getVal(functionalProfile, dataPoint)``: read the current value.
* ``setVal(functionalProfile, dataPoint, value)``: write a value.
* ``subscribe(functionalProfile, dataPoint, callback)``: receive values asynchronously.

The communication flows are as follows:

.. code-block:: none

    setVal:
    [Communicator] -- msg(set value) --> [Broker] -- msg(set value) --> [Device]

    getVal:
    [Communicator] -- msg(read cmd) ---> [Broker] -- msg(read cmd) ---> [Device]
    [Communicator] <-- msg(read resp) -- [Broker] <-- msg(read resp) -- [Device]

    subscribe:
    [Communicator] <-- msg(value) ------ [Broker] <-- msg(value) ------ [Device]
                   <-- msg(value) ------ [Broker] <-- msg(value) ------
                   <-- msg(value) ------ [Broker] <-- msg(value) ------

Depending on the device, the following combinations of message elements are possible:

.. list-table::
    :header-rows: 1
    :widths: 25 40 35

    * - :term:`Data Point`
      - Message elements
      - Supported functions
    * - Read-only, subscribe only
      - ``<inMessage>``
      - ``subscribe()``
    * - Read-only
      - ``<readCmdMessage>`` and ``<inMessage>``
      - ``getVal()``, ``subscribe()``
    * - Write-only
      - ``<writeCmdMessage>``
      - ``setVal()``
    * - Read-write
      - ``<readCmdMessage>``, ``<writeCmdMessage>`` and ``<inMessage>``
      - ``getVal()``, ``setVal()``, ``subscribe()``

A read-only :term:`Data Point` that supports ``subscribe()`` only has no read command. The device publishes the
values on the topic of the ``<inMessage>``:

.. code-block:: xml

    <messagingDataPointConfiguration>
        <messagingDataType>
            <number/>
        </messagingDataType>
        <inMessage>
            <topic>sensors/analogue/voltage_dc_in1</topic>
        </inMessage>
    </messagingDataPointConfiguration>

A read-write :term:`Data Point` uses all three message elements. The ``<readCmdMessage>`` triggers the device to send
the value, which is received with the ``<inMessage>``:

.. code-block:: xml

    <messagingDataPointConfiguration>
        <messagingDataType>
            <number/>
        </messagingDataType>
        <readCmdMessage>
            <topic>sensors/analogue/voltage_dc_in1</topic>
            <template>{ "command": "read" }</template>
        </readCmdMessage>
        <writeCmdMessage>
            <topic>actuator/analogue/voltage_dc_out1</topic>
            <template>{ "command": "write", "value": [[value]] }</template>
        </writeCmdMessage>
        <inMessage>
            <topic>sensors/analogue/voltage_dc_in1</topic>
        </inMessage>
    </messagingDataPointConfiguration>


.. _message_filter:

Message Filter
..............

If several :term:`Data Points` receive messages on the same topic, the ``<filter>`` element of the ``<inMessage>``
selects the messages that belong to the :term:`Data Point`. The filter contains one of the following elements:

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Filter
      - Description
    * - ``<plaintextFilter>``
      - Accepts the message if the payload matches the regular expression in ``<matchesRegex>``.
    * - ``<jmespathFilter>``
      - Applies the JMESPath expression in ``<query>`` to the payload, and accepts the message if the result matches
        the regular expression in ``<matchesRegex>``.
    * - ``<jsonataFilter>``
      - Same as ``<jmespathFilter>``, but with a JSONata expression in ``<query>``.
    * - ``<regexFilter>``
      - Same as ``<jmespathFilter>``, but with a regular expression in ``<query>``.
    * - ``<xpapathFilter>``
      - Same as ``<jmespathFilter>``, but with an XPath expression in ``<query>``. Note: the element name is
        misspelled in the schema and will be corrected to ``<xpathFilter>`` in the next major version.

Example: accept only messages of the sensor with ID 1, and read the value from the message:

.. code-block:: xml

    <inMessage>
        <topic>sensors/analogue</topic>
        <filter>
            <jmespathFilter>
                <query>sensorId</query>
                <matchesRegex>1</matchesRegex>
            </jmespathFilter>
        </filter>
        <responseQuery>
            <queryType>JMESPathExpression</queryType>
            <query>value</query>
        </responseQuery>
    </inMessage>


.. _<dataType>:

Generic inteface <dataType>
"""""""""""""""""""""""""""

The following data type are defined for the generic interface:

.. table::

    ========== ==============================
    type       description
    ========== ==============================
    boolean     a boolean value
    int8        8 bit signed integer
    int16       16 bit signed integer
    int32       32 bit signed integer
    int64       64 bit signed integer
    int8U       8 bit unsigned integer
    int16U      16 bit unsigned integer
    int32U      32 bit unsigned integer
    int64U      64 bit unsigned integer
    float32     32 bit floating point number (float)
    float64     64 bit floating pount number (double)
    dateTime    date/time format device specific
    string      ASCII string
    enum        enumerated values, mapping generic-device is defined in the data point configuration
    bitmap      bitmap values, mapping generic-device is defined in the data point configuration
    json        a JSON object or a JSON array
    ========== ==============================


.. _data_query_expressions:

Data query expressions
""""""""""""""""""""""

REST-API and Messaging interfaces allow extracting the :term:`Data Point` value from the API response or incoming
messages unsing query expressions in several query languages. The query is defined by the following XML:

For API responses from the device use ``<responseQuery>``:

.. code:: xml

   <responseQuery>
      <queryType>...see table below...</queryType>
      <query>...query expression in the language defined by the qureyType</query>
    </responseQuery>

To transform a generic API request to the format required by the device use ``<templateQuery>``

.. code:: xml

    <templateQuery>
      <queryType>...see table below...</queryType>
      <query>...query expression in the language defined by the qureyType</query>
    </templateQuery>

The table below shows the available query language expressions.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - ``<queryType>``
      - description
    * - JMESPathExpression
      - Uses JMES path language to query a JSON object. See `JMES Path Org <https://jmespath.org/>`__ for a language description.
    * - XPathExpression
      - Uses XPath to query an XML response/message. See `W3C XPath <https://www.w3.org/TR/xpath/>`__ for the language specification.
    * - RegularExpression
      - Uses a regular expression to extract a value from the response/message. See `Wikipedia Regular Expressions <https://en.wikipedia.org/wiki/Regular_expression>`__
    * - JMESPathMapping
      - JMESPathMapping allows re-structure an array of JSON objects as received from the device, to a JSON object array
        on the generic interface using JMESPath expressions. See `jmes_path_mapping`_ .
    * - JSONataExpression
      - Uses JSONata expressions to re-structure JSON objects as received from the device to a JSON object as defined in
        the generic interface. See `JSONata <https://jsonata.org/>`__

.. _jmes_path_mapping:

JMESPathMapping
"""""""""""""""

The JMESPath mapping allows re-structuring JSON data from on representation to another JSON representation by using
JMESPath expressions.

Example
.......

The JSON data on the device interface:

.. code:: json

     [
        {
            "start_timestamp": "2025-10-03T00:00:00+02:00",
            "end_timestamp": "2025-10-03T00:15:00+02:00",
            "vario_plus": 23.75,
            "vario_grid": 5.86,
            "dt_plus": 21.3,
            "unit": "Rp./kWh"
        },
        {
            "start_timestamp": "2025-10-03T00:15:00+02:00",
            "end_timestamp": "2025-10-03T00:30:00+02:00",
            "vario_plus": 23.04,
            "vario_grid": 5.2,
            "dt_plus": 21.3,
            "unit": "Rp./kWh"
        }
    ]


The JSON data required on the generic interface:

.. code:: json

    [
      {
        "start_timestamp": "2025-10-03T00:00:00+02:00",
        "end_timestamp": "2025-10-03T00:15:00+02:00",
        "integrated": [
          {
            "value": 23.75,
            "unit": "Rp./kWh"
          }
        ]
      },
      {
        "start_timestamp": "2025-10-03T00:15:00+02:00",
        "end_timestamp": "2025-10-03T00:30:00+02:00",
        "integrated": [
          {
            "value": 23.04,
            "unit": "Rp./kWh"
          }
        ]
      }
    ]

The JSONMapping is as follows:

.. code:: xml

  <responseQuery>
    <queryType>JMESPathMapping</queryType>
    <jmesPathMappings>
      <mapping>
        <from>[*].start_timestamp</from>
        <to>[*].start_timestamp</to>
      </mapping>
      <mapping>
        <from>[*].end_timestamp</from>
        <to>[*].end_timestamp</to>
      </mapping>
      <mapping>
        <from>[*].{{tariff_name}}</from>
        <to>[*].integrated[*].value</to>
      </mapping>
      <mapping>
        <from>[*].unit</from>
        <to>[*].integrated[*].unit</to>
      </mapping>
    </jmesPathMappings>
  </responseQuery>

.. _value_mapping:

Value Mapping
"""""""""""""

If the value representation of the generic API differs from the value representation of the :term:`Product` device use
``<valueMapping>`` to map the values.:

.. code:: xml

   <valueMapping>
    <mapping>
      <genericValue>false</genericValue>
      <deviceValue>off</deviceValue>
    </mapping>
    <mapping>
      <genericValue>true</genericValue>
      <deviceValue>on</deviceValue>
    </mapping>
  </valueMapping>


.. _dynamic_request_parameters:

Dynamic Request Parameters
""""""""""""""""""""""""""

If a (single) request execution needs parameters you can use square brackets ``[[ ...some placeholder.. ]]``
(not to be confused with configuration parameters in curly brackets ``{{.}}``).

There are two cases for dynamic parameters:

* Request to WRITE a value to the device.
* Request to READ data from the the device.

**WRITE commands**

WRITE requests need a mandatory ``[[value]]`` parameter that takes the value to be written to the device.

Example setting the current limit of flex management device:

.. code:: xml

    <restApiWriteServiceCall>
      <requestHeader>
        <header>
          <headerName>Accept</headerName>
          <value>application/json</value>
        </header>
        <header>
          <headerName>Content-Type</headerName>
          <value>application/json</value>
        </header>
      </requestHeader>
      <requestMethod>POST</requestMethod>
      <requestPath>/v1/flex_management/setting</requestPath>
      <requestBody>{"CurrentLimit":[[value]]}</requestBody>
    </restApiWriteServiceCall>

The current limit given by the generic API command, e.g. the SGr Java library ``setVal("<profileName>", "<dataPointName>", realValue)``
will replace the the dynamic parameter placeholder [[value]] with the 'real' value.

**READ commands**

READ commands can also have dynamic query parameters within the request.

Example a dynamic tariff request needs start and end date/time:

.. code:: xml

  <restApiDataPointConfiguration>
    <dataType>JSON_object</dataType>
    <restApiReadServiceCall>
      <requestHeader>
        <header>
          <headerName>Accept</headerName>
          <value>application/json</value>
        </header>
      </requestHeader>
      <requestMethod>GET</requestMethod>
      <requestPath>/tariffe</requestPath>
      <requestQuery>
        <parameter>
          <name>tariff_type</name>
          <value>total</value>
        </parameter>
        <parameter>
          <name>start</name>
          <value>[[start_timestamp]]</value>
        </parameter>
        <parameter>
          <name>end</name>
          <value>[[end_timestamp]]</value>
        </parameter>
      </requestQuery>
      <responseQuery>
        <queryType>JSONataExpression</queryType>
        <query>
          <![CDATA[
            dynamic_prices[].{
              "start_timestamp": start_timestamp,
              "end_timestamp": end_timestamp,
              "integrated": total[].{
                "value": value,
                "unit": $replace(unit, '_', '/'),
                "component": component
              }
            }
          ]]>
        </query>
      </responseQuery>
    </restApiReadServiceCall>
  </restApiDataPointConfiguration>

The example above uses [[start_timestamp]] and [[end_timestamp]] to request dynamic tariff records for a given
period.  [[start_timestamp]] and [[end_timestamp]] are replaced by the values given in the generic API request.

Example using the SGrJava commhandler libray:

.. code:: Java

    var requestParams = new Properties();
    requestParams.put("start_timestamp", "2026-01-01");
    requestParams.put("end_timestamp", "2026-01-31");

    getVal("<functionalProfileName>", "<dataPointName>", requestParams)

The SGrJava commhandler library will then replace `start_timestamp`/`end_timestamp` contained in ``requestParams``
with the corresponding timestamp values.


.. _eid_file_naming:

File Naming Scheme
------------------

:term:`Product Description Files` (:term:`EID`) should have the following file naming convention:

.. code-block:: none

    SGr_[LevelOfOperation]_[ManufacturerId]_[DeclarationId]_[Manufacturer]_[ProductName]_V[PrimaryVersion].[SecondaryVersion].xml

with:

* ``LevelOfOperation``: the level of operation of the :term:`Product` (see :ref:`level_of_operation`) with 2 digits,
  a leading ``0`` and without ``m``. For example ``04`` for level 4 or 4m, ``00`` for monitoring only (m).
* ``ManufacturerId``: identifier of the manufacturer, maintained by the SmartGridready declaration office.
  Use ``mmmm`` if not yet known.
* ``DeclarationId``: identifier of the declaration, maintained by the SmartGridready declaration office.
  Use ``dddd`` if not yet known.
* ``Manufacturer``: short manufacturer name, if possible one word.
* ``ProductName``: short product name, if possible one word.
* ``PrimaryVersion`` / ``SecondaryVersion``: the first two parts of the ``<versionNumber>`` of the :term:`EID`
  (see :ref:`<deviceInformation>`). They must be the same as in the file name.

If there are several :term:`EID` files for the same :term:`Product` with different interfaces, the interface can
optionally be added to the file name, e.g. ``RestAPI``, ``MQTT``, ``Modbus``, ``ModbusRTU``, ``ModbusTCP``:

.. code-block:: none

    SGr_[LevelOfOperation]_[ManufacturerId]_[DeclarationId]_[Manufacturer]_[ProductName]_[Interface]_V[PrimaryVersion].[SecondaryVersion].xml

Example: ``SGr_00_mmmm_dddd_Shelly_Pro3EM_RestAPILocalBasicAuth_V1.0.xml``


SmartGridready :term:`Product` Library
--------------------------------------

The currently available Product Description Files (:term:`EID`) are listed on the
`SmartGridready Product Library <https://library.smartgridready.ch/Device>`_

You can add a serach filter by modifying the base URL and adding query parameters.
Use the following base URL:

.. code-block:: text

    https://library.smartgridready.ch/Device

and add http query parameters like:

.. code-block:: text

    https://library.smartgridready.ch/Device?manufacturer=Shelly&interface=RESTfulJSON

Each parameter can contain a comma separated list of filter values:

.. code-block::

    ...&interface=RESTfulJSON,Modbus&...

Available parameters are:

* release (aliases: state, releaseState)
* test (aliases: testState)
* manufacturer (aliases: manufacturerName)
* device (aliases: deviceName, product, productName)
* interface (aliases: -)
* category (aliases: deviceCategory)
* fpCategory (aliases: functionalProfileCategory)
* fpType (aliases: functionalProfileType)
* level (aliases: levelOfOperation)




Product EI-XML Documentation on GitHub
--------------------------------------

`Product External Interface XML <https://github.com/SmartGridready/SGrSpecifications/blob/master/doc/product.md>`_


.. toctree::
    :caption: Contents
    :maxdepth: 3
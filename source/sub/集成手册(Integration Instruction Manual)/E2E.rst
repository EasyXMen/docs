======================================
E2E
======================================

1 术语与简写 (Terms and Abbreviations)
============================================================================

1.1 术语 (Terms)
--------------------------------

.. list-table::
    :header-rows: 1

    * - 术语(Term)
      - 解释(Explanation)
    * - 计数器(Counter)
      - Counter, 计数器(Counter, counter)
    * - 唯一标识符(Unique identifier)
      - DataID, 唯一标识符(DataID, unique identifier)

1.2 简写 (Abbreviations)
------------------------------------------------

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explanation)
    * - BSW
      - Basic Software
      - 基础软件层(Basic software layer)
    * - E2EL
      - End-to-End Communication Protection Library
      - 端到端通信保护库(End-to-end communication protection library)
    * - API
      - Application Programming Interface
      - 应用程序接口(Application Programming Interface)
    * - Crc
      - Cyclic Redundancy Check
      - 循环冗余校验(Cyclic Redundancy Check)
    * - SWC
      - Software Component
      - 应用层软件组件(Application layer software components)
    * - VFB
      - Virtual Function Bus
      - 虚拟功能总线(Virtual function bus)
    * - Rte
      - Run-Time Environment
      - 运行时环境(Runtime environment)
    * - Com
      - Communication
      - 通信(Communication)
    * - E2EXf
      - E2ETransformer
      - 端到端传输(End-to-end transmission)

2 简介 (Introduction)
==========================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行E2E安全通信集成，包括Xfrm模块（E2EXf，ComXf，SomeIpXf）。

This integration manual is used to guide customers in E2E secure communication integration, including the Xfrm module (E2EXf, ComXf, SomeIpXf).


2.2 相关模块介绍 (Introduction to Related Modules)
----------------------------------------------------------------------------------------------------

E2E安全通信各配置模块的功能介绍，参见集成需求章节。

For an introduction to the functions of each configuration module for E2E secure communication, see the integration requirements section.


使用源码和配置工具，进行集成的步骤。

Steps for integration using source code and configuration tools.


.. list-table::
    :header-rows: 1
    :widths: 1 4

    * - 模块名(Module name)
      - 功能(Features)
    * - Crc
      - 循环冗余校验模块(Cyclic Redundancy Check module)
    * - Xfrm
      - Xfrm模块根据E2E 保护的数据的<transformerId>以及配置各类型 profile实现E2E保护(The Xfrm module implements E2E protection based on the <transformerId> of the data protected by E2E and the configuration of various types of profiles.)

2.3 集成介绍 (Introduction to Integration)
------------------------------------------------------------------------------------

集成 E2E 安全通信的 SWC 方式主要包括以下 3 个步骤：

The SWC approach for integrating E2E secure communication mainly includes the following 3 steps:


1.在 SWC 工具中导入 DBC 文件、应用组件和服务组件，创建并连接端口，完成配置后导出萃取文件；

1.Import DBC files, application components, and service components in the SWC tool, create and connect ports, and export the extraction file after completing the configuration;

2.在 BSW 工具中导入萃取文件，完成相关配置，导出服务封装文件并生成配置代码；

2.Import the extraction file in the BSW tool, complete the relevant configuration, export the service encapsulation file, and generate the configuration code;

3.编译 BSW 基础软件、SWC 应用软件和生成的配置代码，生成可执行文件。

3.Compile the BSW basic software, SWC application software, and the generated configuration code to generate an executable file.


3 协议栈配置及代码生成 (Protocol Stack Configuration and Code Generation)
==================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

E2E安全通信的集成分为SWC和BSW两种方式：常用SWC方式集成，若具备 SWC 工具的使用权限，可参照协议栈 SWC 配置章节进行相应操作。

The integration of E2E secure communication is divided into two approaches: SWC and BSW. The commonly used SWC integration method is as follows: if you have the permission to use the SWC tool, you can perform the corresponding operations according to the SWC configuration chapter of the protocol stack.


3.2 SWC配置 (SWC Configuration)
--------------------------------------------------------------

3.2.1 DBC准备 (DBC Preparation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

导入所需信号与信号组，供SWC配置使用。

Import the required signals and signal groups for SWC configuration.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc010.png
    :align: center
    :width: 40%

3.2.2 SWC工程配置(ComXf) -SR通信 (SWC Engineering Configuration (ComXf) - SR Communication)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.2.1 新建SWC工程 (Create a new SWC project)
********************************************************************************************

工具New Project，新建SWC工程。

Tool New Project, create a new SWC project.


3.2.2.2 导入DBC文件 (Import DBC file)
**************************************************************************

选择要导入的DBC文件，选择要导入的节点以及所需的相关message，最后点击finish完成。

Select the DBC file to import, select the node to import and the required related messages, and finally click Finish to complete.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc030.png
    :align: center
    :width: 100%

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc040.png
    :align: center
    :width: 100%

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc050.png
    :align: center
    :width: 100%

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc060.png
    :align: center
    :width: 100%
  

3.2.2.3 新建数据类型 (Create a new data type)
******************************************************************************************

① 新建应用数据类型:ADT_XF_Comxf_Struct

① New application data type: ADT_XF_Comxf_Struct


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc070.png
    :align: center
    :width: 100%

按照表格中的结构配置应用数据类型，按照图示的方法依次创建：ADT_XF_Comxf_Struct、ADT_Boolean。此外ADT_XF_Struct_5、ADT_XF_ArrayU8_2、ADT_S8、ADT_float32、ADT_U8按照相同方法创建即可。

Configure the application data types according to the structure in the table, and create them sequentially using the method shown in the figure: ADT_XF_Comxf_Struct, ADT_Boolean. In addition, ADT_XF_Struct_5, ADT_XF_ArrayU8_2, ADT_S8, ADT_float32, and ADT_U8 can be created using the same method.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc080.png
    :align: center
    :width: 100%

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc090.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc100.png
    :width: 100%
    :align: center

② 新建实现数据类型IDT_XF_Comxf_Struct

② Create a new implementation data type IDT_XF_Comxf_Struct.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc110.png
    :width: 100%
    :align: center

实现数据类型中创建结构体，创建子元素，并将所有子元素最终引用到对应的基础类型。此处以其中一种子元素配置为例演示，其他子元素配置类似。

In implementing data types, create a struct, create child elements, and ultimately reference all child elements to the corresponding base types. Here, one type of child element configuration is used as an example for demonstration; other child element configurations are similar.


1.首先创建子元素的实现数据类型并关联对应基础数据类型：IDT_XF_Struct_5和IDT_XF_ArrayU8_2

1.First, create the implementation data types of the child elements and associate them with the corresponding base data types: IDT_XF_Struct_5 and IDT_XF_ArrayU8_2.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc120.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc130.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc140.png
    :width: 100%
    :align: center

2.其次创建最外层实现数据类型，并建立引用关系

2.Next, create the outermost implementation data type and establish reference relationships.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc150.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc160.png
    :width: 100%
    :align: center

③ 新建TypeMappingSet，关联应用数据类型和实现数据类型

③ Create a new TypeMappingSet, associating application data types with implementation data types.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc170.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc180.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc190.png
    :width: 100%
    :align: center

3.2.2.4 新建接口InterFace (Create a new interface InterFace)
************************************************************************************************************************

①创建SR接口

① Create SR interface.



此处创建SR接口SRIF_XFRM_ComXf，数据元素vdp_comxf关联应用数据类型ADT_XF_Comxf_Struct

Create the SR interface SRIF_XFRM_ComXf here, with data element vdp_comxf associated with application data type ADT_XF_Comxf_Struct.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc200.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc210.png
    :width: 100%
    :align: center

3.2.2.5 创建应用组件 (Create application components)
********************************************************************************************************

①创建1个应用组件并命名SWC_XfrmInterEcu

① Create an application component and name it SWC_XfrmInterEcu.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc220.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc230.png
    :width: 100%
    :align: center

②组件关联要使用到的数据类型映射

② Data type mapping required for component association


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc240.png
    :width: 100%
    :align: center

3.2.2.6 组件内新建Port(PPort,Rport)发送端口或接收端口 (Create a new Port (PPort, Rport) within the component as a sending port or receiving port)
**************************************************************************************************************************************************************************************************************************************************************************************************

Communication中的Sender，Receiver分别代表PPORT和RPORT

In Communication, Sender and Receiver represent PPORT and RPORT, respectively.


1.PPORT: P_SRIF_XFRM_ComXf
 
2.RPORT: R_SRIF_XFRM_ComXf
        

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc250.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc260.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc270.png
    :width: 100%
    :align: center

3.2.2.7 创建RE (Create RE (functions run by application code, including triggered events and executable actions))
**********************************************************************************************************************************************************************************************************************************

①创建RE

① Create RE


1.RE_runnable_Xfrm_Send

2.RE_runnable_Xfrm_Rev


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc280.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc290.png
    :width: 100%
    :align: center

②配置动作

② Configure actions


1.发送端，配置非队列显式写

1.Sender side, configure non-queue explicit write


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc300.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc310.png
    :width: 100%
    :align: center

2.接收端配置非队列显式读

2.Receiver configured for non-queued explicit read


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc320.png
    :width: 100%
    :align: center

③配置触发事件

③ Configure trigger events.


1.发送端配周期事件

1.Sender configured with periodic events


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc330.png
    :width: 100%
    :align: center  

2.接收端配DRE事件

2.The receiving end is equipped with DRE events


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc340.png
    :width: 100%
    :align: center

3.2.2.8 ComXf序列化配置 (ComXf Serialization Configuration)
**********************************************************************************************************************

①新建Transformation Sets序列化配置

① Create a new Transformation Sets serialization configuration.


data TransformationSet_ComXf


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc350.png
    :width: 100%
    :align: center

②新建TransformationTechnology配置

② Create a new TransformationTechnology configuration.


协议相关配置如图配置即可，其中inPlace不勾选为out-of-place

The protocol-related configuration can be set as shown in the figure, where inPlace is unchecked for out-of-place.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc360.png
    :width: 100%
    :align: center

③新建Data Tranformation并配置transformerChains

③ Create a new Data Transformation and configure transformerChains.


TransformationTechnology_ComXf：transformerChains选择第②步中创建的TransformationTechnology（TransformationTechnology_ComXf）

TransformationTechnology_ComXf: In transformerChains, select the TransformationTechnology (TransformationTechnology_ComXf) created in step ②.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc370.png
    :width: 100%
    :align: center

3.2.2.9 Isignal/ISignalGroup Tranformation配置 (Isignal/ISignalGroup Transformation Configuration)
****************************************************************************************************************************************************************************************************

因为是ComXf序列化，选择ISignalGroup Tranformation配置，并完成Tx和Rx的配置

Because it is ComXf serialization, select the ISignalGroup Transformation configuration and complete the Tx and Rx configurations.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc380.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc390.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc400.png
    :width: 100%
    :align: center

3.2.2.10 组件创建完成后，在composition中创建Ecu Composition进行连接 (After the component creation is complete, create an Ecu Composition in the composition for connection)
******************************************************************************************************************************************************************************************************************************************************************************************************************************************************

①在Composition Component Types右键新增Ecu Composition Component Types
Composition_Xfrm

① Right-click under Composition Component Types to add an Ecu Composition Component Types
Composition_Xfrm


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc410.png
    :width: 100%
    :align: center

②双击打开新建的部件，将上面配置的SWC_XfrmInterEcu组件拖入（也可以在界面右键新建引入）

② Double-click to open the newly created component, and drag in the SWC_XfrmInterEcu component configured above (you can also right-click to create a new introduction in the interface).


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc420.png
    :width: 100%
    :align: center  

③ECU间通信，创建代理接口，port建立与代理端口同方向的连接

③ Communication between ECUs, create a proxy interface, and establish a connection between the port and the proxy port in the same direction.


说明：（ECU间）代理端口使用Delegation Connector Mode连接

Note: (Between ECUs) The proxy port is connected using Delegation Connector Mode.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc430.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc440.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc450.png
    :width: 100%
    :align: center

④将EcuComposition(Compostion_Xfrm)拖入RootComposition

④ Drag EcuComposition(Composition_Xfrm) into RootComposition.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc460.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc470.png
    :width: 100%
    :align: center

3.2.2.11 新建System和EcuInstance (Create System and EcuInstance)
********************************************************************************************************************************

1.这里因为导入了DBC，自动创建了EcuInstance，如果不导入DBC需要手动创建

1.Here, because DBC is imported, EcuInstance is automatically created; if DBC is not imported, it needs to be created manually.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc480.png
    :width: 100%
    :align: center

2.新建System

2.Create New System


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc490.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc500.png
    :width: 100%
    :align: center

3.2.2.12 建立信号（组）与代理端口的映射关系 (Establish the mapping relationship between signals (groups) and proxy ports)
**************************************************************************************************************************************************************************************************************************************************

①信号（组）选择对应DEP/Trigger映射

① Signal (group) selection corresponds to DEP/Trigger mapping.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc510.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc520.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc530.png
    :width: 100%
    :align: center

②手动调整signal顺序

参考数据类型调整comxf_tx_grp_comxf_tx和comxf_rx_grp_comxf_rx子信号映射的port元素

② Manually adjust the signal order.

Refer to the data type to adjust the port elements mapped to the comxf_tx_grp_comxf_tx and comxf_rx_grp_comxf_rx sub-signals.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc540.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc550.png
    :width: 100%
    :align: center

3.2.2.13 萃取arxml (Extract arxml)
********************************************************************

①双击上一步新建的System或者点击功能栏中的萃取图标

① Double-click the System newly created in the previous step or click the extraction icon in the function bar.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc560.png
    :width: 100%
    :align: center  

②ECU右键点击萃取，选择存放的位置即可（萃取时会校验配置，也可以先点击功能栏中的校验按钮进行校验）

② Right-click the ECU and select Extract, then choose the storage location (the configuration will be verified during extraction; you can also click the Verify button in the function bar to verify first).


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc570.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc580.png
    :width: 100%
    :align: center

3.3 SWC工程配置(SomeIpXf)- CS通信 (SWC Engineering Configuration (SomeIpXf) - CS Communication)
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

在上一步创建的工程中，继续配置SomeIpXf序列化（CS通信）

In the project created in the previous step, continue to configure SomeIpXf serialization (CS communication).


3.3.1 新建数据类型 (Creating a new data type)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

创建SomeIpXf序列化需要的数据类型（应用数据类型和实现数据类型，以及数据映射关系）

Create the data types required for SomeIpXf serialization (application data types and implementation data types, as well as data mapping relationships).


①新建应用数据类型ADT_XF_SomeIp_Struct

根据自己实际需求设计数据结构，下面表格中的数据类型配置为本次演示的数据类型

① Create a new application data type ADT_XF_SomeIp_Struct.

Design the data structure according to your actual needs. The data type configuration in the table below is the data type for this demonstration.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc590.png
    :width: 100%
    :align: center

1.创建所需应用数据类型：ADT_XF_2D_ArrayU8

1.Create the required application data type: ADT_XF_2D_ArrayU8


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc600.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc610.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc620.png
    :width: 100%
    :align: center

2.创建动态数组ADT_XF_ArrayDynU8_4

2.Create dynamic array ADT_XF_ArrayDynU8_4


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc630.png
    :width: 100%
    :align: center  

②新建实现数据类型

② Create and implement data types.


1.创建IDT_XF_2D_ArrayU8

1.Create IDT_XF_2D_ArrayU8


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc640.png
    :width: 100%
    :align: center

2.创建实现数据类型，动态数组 IDT_XF_ArrayDynU8_4，新建时选Record类型Size映射uint8，data为Array类型最终映射到uint8，且最大长度配置为4

2.Create an implementation data type, dynamic array IDT_XF_ArrayDynU8_4. When creating, select Record type Size mapping to uint8, data as Array type ultimately mapping to uint8, and configure the maximum length as 4.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc650.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc660.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc670.png
    :width: 100%
    :align: center

③配置TypeMappingSet数据映射关系

③ Configure the TypeMappingSet data mapping relationship.


未映射的数据类型，继续在已创建的TypeMappingSet “DTM_XF”中做映射

Unmapped data types, continue mapping in the created TypeMappingSet "DTM_XF"


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc680.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc690.png
    :width: 100%
    :align: center

3.3.2 新建接口Interface (Create a new interface Interface)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

创建CS接口

Create a CS interface.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc700.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc710.png
    :width: 100%
    :align: center

3.3.3 组件内新建Port (Create a new Port within the component (client and server))
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

创建client：R_CSIF_XFRM_SomeIpXf_rr和server：P_CSIF_XFRM_SomeIpXf_rr，且勾选Transformation Error Handling。Server port根据自己的需要配置queue Length大小。

Create client: R_CSIF_XFRM_SomeIpXf_rr and server: P_CSIF_XFRM_SomeIpXf_rr, and check Transformation Error Handling. Configure the queue Length size for the Server port according to your needs.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc720.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc730.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc740.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc750.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc760.png
    :width: 100%
    :align: center

3.3.4 RE配置 (RE Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①创建RE

① Create RE


创建所需的RE_runnable_Xfrm_client、RE_runnable_Xfrm_server、RE_runnable_async_callresult

Create the required RE_runnable_Xfrm_client, RE_runnable_Xfrm_server, RE_runnable_async_callresult


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc770.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc780.png
    :width: 100%
    :align: center

②配置Access Points

② Configure Access Points


RE_runnable_Xfrm_client中配置client端的动作：异步调用点

Configure the client-side actions in RE_runnable_Xfrm_client: asynchronous invocation point


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc790.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc800.png
    :width: 100%
    :align: center

③配置触发事件

③ Configure trigger events.


1.RE_runnable_Xfrm_client中配置周期事件

1.Configure periodic events in RE_runnable_Xfrm_client


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc810.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc820.png
    :width: 100%
    :align: center

2.在RE_runnable_async_callresult中创建 AsynchronousServerCallReturnsEvent事件，图中选On Operation Call Returns Event

2.Create an AsynchronousServerCallReturnsEvent in RE_runnable_async_callresult, and in the diagram, select On Operation Call Returns Event.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc830.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc840.png
    :width: 100%
    :align: center

3.在RE_runnable_Xfrm_server中创建OperationInvokedEvent，图中选On Operation Invocation...

3.Create an OperationInvokedEvent in RE_runnable_Xfrm_server, select On Operation Invocation... in the figure.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc850.png
    :width: 100%
    :align: center

3.3.5 SomeIpXf序列化配置 (SomeIpXf Serialization Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①新建Transformation Sets序列化配置

① Create a new Transformation Sets serialization configuration.


新建Transformation Sets并命名dataTransformationSet_SomeIpXf

Create a new Transformation Sets and name it dataTransformationSet_SomeIpXf.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc860.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc870.png
    :width: 100%
    :align: center

②新建TransformationTechnology配置

② Create a new TransformationTechnology configuration.


TransformationTechnology_SomeIpXf配置信息参考图中配置。HeaderLength长度为64

TransformationTechnology_SomeIpXf configuration information refer to the configuration in the figure. HeaderLength length is 64


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc880.png
    :width: 100%
    :align: center

③新建SOMEIPTransformationDescription配置

③ Create a new SOMEIPTransformationDescription configuration.


这里的byteOrder配置的小端序，你也可以根据你实际的需求选择其他配置

The byteOrder here is configured as little-endian, but you can also choose other configurations based on your actual needs.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc890.png
    :width: 100%
    :align: center

④新建Data Tranformation并配置transformerChains

④ Create a new Data Transformation and configure transformerChains.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc900.png
    :width: 100%
    :align: center

3.3.6 Isignal/ISignalGroup Tranformation配置 (Isignal/ISignalGroup Transformation Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc910.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc920.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc930.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc940.png
    :width: 100%
    :align: center

3.3.7 在composition中已创建的Ecu Composition进行连接 (Connect the Ecu Composition already created in the composition)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①Ecu Composition已创建，若未创建可参考ComXf的配置演示

① Ecu Composition has been created. If not, refer to the configuration demonstration of ComXf.


②创建代理端口

② Create a proxy port.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc950.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc960.png
    :width: 100%
    :align: center

备注：也可以在下面的页面进行创建和维护。修改相应name便于维护

Note: You can also create and maintain on the following page. Modify the corresponding name for easy maintenance.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc970.png
    :width: 100%
    :align: center

③port连接代理端口

③ The port connects to the proxy port.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc980.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc990.png
    :width: 100%
    :align: center

说明：若想维护代理端口，参考下图

Note: To maintain the proxy port, refer to the figure below.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1000.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1010.png
    :width: 100%
    :align: center

3.3.8 建立信号（组）与代理端口的映射关系 (Establish the mapping relationship between signals (groups) and agent ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①Isignal/ISignalGroup Tranformation中在Isignal内创建Operation

① Create an Operation within ISignal in ISignal/ISignalGroup Transformation.


1.Client_tx 选callSignal

1.Client_tx select callSignal

2.Client_rx 选returnSignal

2.Client_rx select returnSignal

3.Sertver_tx选returnSignal

3.Server_tx select returnSignal

4.Sertver_rx选callSignal

4.Server_rx select callSignal


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1020.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1030.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1040.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1050.png
    :width: 100%
    :align: center

3.3.9 ISignaIPdu信号种类配置 (ISignaIPdu Signal Type Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

使用Ldcom的，在对应ISignaIPdu中category配置为ldcom（不区分大小写），目的是为了再BSW中导入萃取文件时，能正确导入ldcom模块

For those using Ldcom, configure the category as ldcom (case-insensitive) in the corresponding ISignaIPdu, so that the ldcom module can be correctly imported when importing the extraction file in the BSW.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1060.png
    :width: 100%
    :align: center

3.3.10 萃取arxml (Extracting arxml)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

参考ComXf序列化配置中的萃取步骤即可

Simply refer to the extraction step in the ComXf serialization configuration.


3.4 SWC工程配置(ComXf+E2E P05) -SR通信 (SWC Project Configuration (ComXf+E2E P05) - SR Communication)
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

在上一步创建的工程中，继续配置ComXf+E2EP05序列化

In the project created in the previous step, continue to configure ComXf+E2EP05 serialization.


3.4.1 新建数据类型 (Creating a new data type)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

创建ComXf+E2EP05序列化需要的数据类型（应用数据类型和实现数据类型，以及数据映射关系）

Create the data types required for ComXf+E2EP05 serialization (application data types and implementation data types, as well as data mapping relationships).


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1070.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1080.png
    :width: 100%
    :align: center

①新建应用数据类型ADT_XF_Comxf_P05 

① Create a new application data type ADT_XF_Comxf_P05


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1090.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1100.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1110.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1120.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1130.png
    :width: 100%
    :align: center

②新建实现数据类型IDT_XF_Comxf_P05

② Create a new implementation data type IDT_XF_Comxf_P05.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1131.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1132.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1133.png
    :width: 100%
    :align: center

③配置TypeMappingSet数据映射关系

③ Configure the TypeMappingSet data mapping relationship.


建立ADT_XF_Comxf_P05和IDT_XF_Comxf_P05的数据映射关系

Establish the data mapping relationship between ADT_XF_Comxf_P05 and IDT_XF_Comxf_P05.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1140.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1150.png
    :width: 100%
    :align: center

3.4.2 新建接口Interface (Create a new interface Interface)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①创建SR接口Interface

① Create SR interface Interface


创建SRIF_XFRM_ComXf_P05

Create SRIF_XFRM_ComXf_P05


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1160.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1170.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1180.png
    :width: 100%
    :align: center

3.4.3 组件内新建Port(PPort,Rport)发送端口或接收端口 (Create a new Port (PPort, RPort) within the component as a sending port or receiving port)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Communication中的Sender，Receiver分别代表PPORT和RPORT

In Communication, Sender and Receiver represent PPORT and RPORT, respectively.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1190.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1200.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1210.png
    :width: 100%
    :align: center

3.4.4 创建RE相关配置 (Create RE-related configurations)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①创建RE

① Create RE


RE使用已有的RE_runnable_Xfrm_Rev和RE_runnable_Xfrm_Send无需新建

RE uses the existing RE_runnable_Xfrm_Rev and RE_runnable_Xfrm_Send without the need to create new ones.


②配置动作

② Configure actions


RE_runnable_Xfrm_Send中新建显式非队列写

Create explicit non-queued write in RE_runnable_Xfrm_Send.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1220.png
    :width: 100%
    :align: center

RE_runnable_Xfrm_Rev中新建显式非队列读

Create an explicit non-queued read in RE_runnable_Xfrm_Rev.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1230.png
    :width: 100%
    :align: center

③配置触发事件

③ Configure trigger events.


RE_runnable_Xfrm_Send中已有周期事件，则可无需再配置周期事件

RE_runnable_Xfrm_Rev中配置DRE事件

If a periodic event already exists in RE_runnable_Xfrm_Send, there is no need to configure a periodic event again.

Configure a DRE event in RE_runnable_Xfrm_Rev.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1240.png
    :width: 100%
    :align: center

3.4.5 ComXf+E2EXf序列化配置 (ComXf+E2EXf Serialization Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①新建Transformation Sets序列化配置

① Create a new Transformation Sets serialization configuration.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1250.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1260.png
    :width: 100%
    :align: center

②新建TransformationTechnology配置

② Create a new TransformationTechnology configuration.


1.创建TransformationTechnology_ComXf 

1.Create TransformationTechnology_ComXf


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1270.png
    :width: 100%
    :align: center

2.创建TransformationTechnology_E2EXf_P05

2.Create TransformationTechnology_E2EXf_P05


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1280.png
    :width: 100%
    :align: center

③E2E协议配置

③ E2E protocol configuration


选择对应profile文件后，会自动填充默认配置数据，部分置灰的不可修改，未置灰的可以根据实际使用情况修改

After selecting the corresponding profile file, the default configuration data will be automatically filled in. Some grayed-out fields cannot be modified, while those not grayed out can be modified according to actual usage.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1290.png
    :width: 100%
    :align: center

④新增Data Transformation配置

④ Add Data Transformation configuration


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1300.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1310.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1320.png
    :width: 100%
    :align: center

3.4.6 Isignal/ISignalGroup Tranformation配置 (Isignal/ISignalGroup Transformation Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1330.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1340.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1350.png
    :width: 100%
    :align: center

【备注】--补充
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

[Note] -- Supplementary
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1.EndToEndTransformationISignalPropsConditional配置

1.EndToEndTransformationISignalPropsConditional configuration


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1360.png
    :width: 100%
    :align: center

2.SOMEIPTransformationISignalPropsConditional配置

2.SOMEIPTransformationISignalPropsConditional configuration


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1370.png
    :width: 100%
    :align: center

3.4.7 创建Ecu Composition进行连接 (Create Ecu Composition for connection)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

①创建Ecu Composition

① Create Ecu Composition


已创建，此处无需创建

Already created, no need to create here.


②创建代理端口并与组件端口连接

② Create a proxy port and connect it to the component port.


1.创建代理端口

1.Create proxy port


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1380.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1390.png
    :width: 100%
    :align: center

2.连接代理端口

2.Connect to the proxy port.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1400.png
    :width: 100%
    :align: center

3.4.8 建立信号（组）与代理端口的映射关系 (Establish the mapping relationship between signals (groups) and proxy ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1.信号组与代理端口连接

1.Signal group connected to proxy port


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1410.png
    :width: 100%
    :align: center

2.调整映射对应关系

2.Adjust the mapping correspondence


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1420.png
    :width: 100%
    :align: center

调整后结果

Adjusted result


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1430.png
    :width: 100%
    :align: center

3.4.9 萃取arxml (Extracting ARXML)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

参考ComXf序列化配置中的萃取步骤即可

Simply refer to the extraction step in the ComXf serialization configuration.



3.4.10 BSW工程配置 (BSW Project Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

前置说明：这里的BSW工程除了RTE模块，其余通信栈模块不做配置分析，默认功能是正常的，只保证RTE生成代码

Preliminary note: In this BSW project, except for the RTE module, no configuration analysis is performed for the other communication stack modules. The default functions are normal, and only the RTE-generated code is guaranteed.


①新建BSW工程

① Create a new BSW project.


1.新建工程，选择对应目录和输入工程名

1.Create a new project, select the corresponding directory, and enter the project name.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1440.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1450.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1460.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1470.png
    :width: 100%
    :align: center

2.选择芯片，并为ECU命名，这里以TC397为例

2.Select the chip and name the ECU; here, take TC397 as an example.


此处可暂不选模块，可以直接从萃取文件导入时再选模块

You can skip selecting a module here for now and instead select the module when importing directly from the extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1480.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1490.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1500.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1510.png
    :width: 100%
    :align: center

②导入萃取文件

② Import the extraction file.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1520.png
    :width: 100%
    :align: center

导入萃取文件，选择CanIf、Ecuc、Com、Pdur、EcuM、Os、RTE和Ldcom模块，然后Finish

Import the extraction file, select the CanIf, Ecuc, Com, Pdur, EcuM, Os, RTE, and Ldcom modules, then Finish.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1530.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1540.png
    :width: 100%
    :align: center

③同步ECU Extract萃取文件

③ Synchronize the ECU Extract extraction file.


在RTE模块中，右键打开编辑器，在打开的页面中选择ECU并点击同步ECU萃取文件

In the RTE module, right-click to open the editor, select the ECU on the opened page, and click Synchronize ECU Extraction File.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1550.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1560.png
    :width: 100%
    :align: center

④RTE-OS同步

④ RTE-OS synchronization


使用RTE-OS一键同步功能，可以自动生成一套默认配置，使RTE和OS关联，其中涉及Task，Event等等的映射关系。如需个性化配置，比如调整优先级以及映射关系等等，可自行调整RTE和OS映射配置。

Using the RTE-OS one-click synchronization function, a set of default configurations can be automatically generated to associate RTE with OS, involving mapping relationships for Tasks, Events, and so on. For personalized configuration, such as adjusting priorities and mapping relationships, you can manually adjust the RTE and OS mapping configurations.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1570.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1580.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1590.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1600.png
    :width: 100%
    :align: center

注意：RTE-OS同步时会覆盖已有的RTE和OS映射相关配置，一般建议一个工程仅第一次使用一次，后续修改配置时，直接在原有配置上修改维护即可。同步时也可以考虑备份。

Note: When synchronizing RTE-OS, existing RTE and OS mapping-related configurations will be overwritten. It is generally recommended to use it only once for the first time in a project. For subsequent configuration modifications, it is sufficient to directly modify and maintain the existing configurations. Backup can also be considered during synchronization.


⑤生成RTE代码

⑤ Generate RTE code.


1.生成RTE代码时，会先提示是否更新描述文件。然后校验，校验通过再生成RTE代码。

1.When generating RTE code, you will first be prompted whether to update the description file. Then validation is performed, and once validation passes, the RTE code is generated.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1610.png
    :width: 100%
    :align: center

.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1620.png
    :width: 100%
    :align: center

2.生成结果在config文件夹下：

2.The generated results are in the config folder:


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1630.png
    :width: 100%
    :align: center

4 代码集成注意事项 (Code integration considerations)
========================================================================================================

对于集成过程中，E2E安全通信模块和用户经常出现的问题，归类总结形成E2E安全通信模块集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, for the issues that frequently occur with the E2E secure communication module and users, categorize and summarize them to form an E2E secure communication module integration constraint checklist. Users need to troubleshoot the constraint items in the table one by one to avoid integration issues.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - Com_Init( ) → Rte_Start( ) → E2EXf_Init_DEFAULT( )；确认 Rte_Start( ) 的返回值为 RTE_E_OK，最后 Rte_State 为 RTE_STATE_RTE_INIT。(Com_Init( ) → Rte_Start( ) → E2EXf_Init_DEFAULT( )；确认 Rte_Start( ) 的返回值为 RTE_E_OK，最后 Rte_State 为 RTE_STATE_RTE_INIT。 (- Com_Init( ) → Rte_Start( ) → E2EXf_Init_DEFAULT( ); confirm that the return value of Rte_Start( ) is RTE_E_OK, and finally Rte_State is RTE_STATE_RTE_INIT.))
    * - 2
      - 核心函数(Core functions)
      - E2E_PXXProtect，E2E_PXXCheck，E2E_PXXProtectInit，E2E_PXXCheckInit，E2E_PXXMapStatusToSM。
    * - 3
      - 栈(Stack)
      - 根据E2E安全通信模块所在OS任务，需分配足够栈空间。(According to the OS task where the E2E secure communication module resides, sufficient stack space needs to be allocated.)
    * - 4
      - 头文件(Header file)
      - 添加E2E安全通信模块代码之后，用户需更新集成开发工具中的头文件路径。调用E2E安全通信模块API的源文件，需包含E2E安全通信模块的头文件。(After adding the E2E secure communication module code, users need to update the header file path in the integrated development tool. Source files that call the E2E secure communication module API must include the header file of the E2E secure communication module.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

E2E安全通信模块调度集成步骤如下：

The steps for scheduling and integrating the E2E secure communication module are as follows:


1.E2E安全通信模块调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.E2E secure communication module scheduling integration requires troubleshooting one by one and implementing the issues listed in the integration constraint checklist to avoid integration errors.


2.编译链接代码，将生成的elf文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.




5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

根据集成后的配置，验证结果如下：

Based on the integrated configuration, the verification results are as follows:


E2E 安全通信报文接收

E2E secure communication message reception


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1640.png
    :width: 100%
    :align: center

注意：这里通过0x14将接收报文0x260的状态故障码发送出去，用户可以根据自己需求使用获取的状态故障码。

Note: Here, the status fault code of the received message 0x260 is sent out via 0x14, and users can utilize the obtained status fault code as needed.

E2E 安全通信报文发送
    
E2E secure communication message sending


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1650.png
    :width: 100%
    :align: center

注意：发送函数调用周期与 Component 周期存在差异，用户需根据实际情况调整。

Note: There is a difference between the function call sending cycle and the Component cycle, and users need to adjust according to actual conditions.


6 问题调试指导 (Problem Debugging Guide)
================================================================================

6.1 数据流 (Data Flow)
--------------------------------------------

关键函数

Key functions


.. list-table::
    :header-rows: 1

    * - 所属模块(Module)
      - 接口函数名(Interface function name)
      - 功能说明(Function Description)
    * - Crc 模块(Crc module)
      - Crc_CalculateCrc8
      - 以 0x1D 为多项式，对 Crc Length 长度数据字节进行 CRC 计算，返回 8bit CRC 校验值(Using 0x1D as the polynomial, perform CRC calculation on the data bytes of Crc Length, and return an 8-bit CRC checksum value.)
    * - 
      - Crc_CalculateCrc8H2F
      - 以 0x2F 为多项式，对 Crc Length 长度数据字节进行 CRC 计算，返回 8bit CRC 校验值(Using 0x2F as the polynomial, perform CRC calculation on the data bytes of Crc Length, and return an 8-bit CRC checksum value.)
    * - 
      - Crc_CalculateCrc16
      - 以 0x1021 为多项式，对 Crc Length 长度数据字节进行 CRC 计算，返回 16bit CRC 校验值(Using 0x1021 as the polynomial, perform CRC calculation on the data bytes of Crc Length, and return the 16-bit CRC check value.)
    * - 
      - Crc_CalculateCrc32
      - 以 0x04C11DB7 为多项式，对 Crc Length 长度数据字节进行 CRC 计算，返回 32bit CRC 校验值(Using 0x04C11DB7 as the polynomial, perform CRC calculation on the data bytes of Crc Length and return the 32-bit CRC check value.)
    * - ComXf 模块(ComXf module)
      - ComXf_Init
      - 初始化 ComXf 模块(Initialize the ComXf module)
    * - 
      - ComXf_Delnit
      - 对 ComXf 进行去初始化操作(Deinitialize ComXf)
    * - 
      - ComXf_<transformerId>
      - 序列化 Rte 提供的信号组数据(Serialize the signal group data provided by Rte.)
    * - 
      - ComXf_Inv_<transformerId>
      - 反序列化 Rte 提供的信号组数据(Deserialize the signal group data provided by Rte)
    * - SomeIpXf 模块(SomeIpXf module)
      - SomeIpXf_Init
      - 初始化 SomeIpXf 模块(Initialize the SomeIpXf module.)
    * - 
      - SomeIpXf_Delnit
      - 对 SomeIpXf 进行去初始化操作(Deinitialize SomeIpXf.)
    * - 
      - SomeIpXf_<transformerId>
      - 序列化 Rte 提供的信号组数据(Serialize the signal group data provided by Rte.)
    * - 
      - SomeIpXf_Inv_<transformerId>
      - 反序列化 Rte 提供的信号组数据(Deserialize the signal group data provided by Rte)
    * - E2EXf 模块(E2EXf module)
      - E2E_PXXProtect
      - 使用 E2E Profile XX 进行数据保护(Use E2E Profile XX for data protection)
    * - 
      - E2E_PXXCheck
      - 使用 E2E Profile XX 进行数据校验(Use E2E Profile XX for data verification)
    * - 
      - E2E_PXXProtectInit
      - 初始化保护状态(Initialize protection state)
    * - 
      - E2E_PXXCheckInit
      - 初始化数据校验状态(Initialize data validation status)
    * - 
      - E2E_PXXMapStatusToSM
      - 将 Profile XX 的数据校验状态映射到通用校验状态，可供 E2E 状态机校验功能使用(Map the data validation status of Profile XX to the generic validation status, which can be used by the E2E state machine validation function.)

E2E程序流

E2E program flow


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1660.png
    :width: 100%
    :align: center

1.Com / LdCom：接收总线报文，向上传递；

1.Com / LdCom: Receive bus messages and pass them upward;


2.Crc：E2EXf 内部调用 Crc_CalculateXX 计算接收报文 CRC；

2.Crc: E2EXf internally calls Crc_CalculateXX to calculate the CRC of the received message;


3.E2EXf：调用 E2E_PXXCheck 执行 E2E 校验，调用E2E_PXXMapStatusToSM更新 E2E 状态机；校验失败则报文不再上送；

3.E2EXf: Call E2E_PXXCheck to perform E2E verification, and call E2E_PXXMapStatusToSM to update the E2E state machine; if verification fails, the message will no longer be sent.


4.RTE：校验通过后，根据通信类型，调用对应转换器 Inv 函数；   
     CAN信号组:调用ComXf_Inv（反序列化）          
     SOME/IP 服务：调用 SomeIpXf_Inv（反序列化）

4.RTE: After the verification is passed, call the corresponding converter Inv function according to the communication type;
          CAN signal group: call ComXf_Inv (deserialization)
          SOME/IP service: call SomeIpXf_Inv (deserialization)


5.APP：使用解析完成的业务数据。

5.APP: Use the parsed business data.


.. image:: ../../_static/集成手册(Integration_Instruction_Manual)/E2E/swc1670.png
    :width: 100%
    :align: center

1.APP：准备待发送业务数据，上报 RTE；

1.APP: Prepare the business data to be sent and report to RTE;


2.RTE：根据通信类型，调用对应转换器函数；

2.RTE: According to the communication type, call the corresponding converter function;


     CAN 信号组：调用 ComXf（序列化）

     SOME/IP 服务：调用 SomeIpXf（序列化）

     CAN signal group: call ComXf (serialization)

         SOME/IP service: call SomeIpXf (serialization)

3.E2EXf：转换器输出后，调用 E2E_PXXProtect，追加 E2E 安全信息 ；

3.E2EXf: After the converter outputs, call E2E_PXXProtect to append E2E safety information;


4.Crc：E2EXf 内部调用 Crc_CalculateXX 计算 CRC

4.Crc: E2EXf internally calls Crc_CalculateXX to calculate CRC.


5.Com / LdCom：底层通信模块，完成报文发送    
     Com：CAN/LIN 报文
     LdCom：车载以太网 SOME/IP 报文

5.Com / LdCom: Underlying communication module, responsible for message transmission
          Com: CAN/LIN messages
          LdCom: Automotive Ethernet SOME/IP messages



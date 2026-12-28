===================
ComM
===================


文档信息(Document Information)
=======================================

版本历史(Version History)
-----------------------------------

.. list-table::
   :widths: 10 10 10 10 20
   :header-rows: 1

   * - 日期(Date)
     - 作者(Author)
     - 版本(Version)
     - 状态(Status)
     - 说明(Description)
   * - 2024/11/29
     - xiaojian.liang
     - V0.1
     - 发布(Release)
     - 首次发布(First release)
   * - 2025/04/04
     - xiaojian.liang
     - V1.0
     - 发布(Release)
     - 正式发布(Official release)

参考文档(References)
----------------------------------
.. 如果没有就不存在该章节，或为None

.. list-table::
   :widths: 10 10 30 10
   :header-rows: 1

   * - 编号(Number)
     - 分类(Classification)
     - 标题(itle)
     - 版本(Version)
   * - 1
     - Autosar
     - AUTOSAR_CP_SRS_ModeManagement.pdf
     - R23-11
   * - 2
     - Autosar
     - AUTOSAR_CP_SWS_COMManager.pdf
     - R23-11

术语与简写(Terms and Abbreviations)
========================================


术语(Term)
------------------


.. list-table::
   :widths: 10 40
   :header-rows: 1
   :stub-columns: 1

   * - 术语(Term)
     - 解释(Explain)

   * - DCM Active Diagnostic Indication
     - DCM指示一个激活的会话。DCM因诊断目的需要通道处于COMM_FULL_COMMUNICATION(DCM indicates an active session. The DCM requires the channel to be in COMM_FULL_COMMUNICATION for diagnostic purposes)

   * - Active wake-up
     - 唤醒来自于主机ECU，例如某个传感器(Wake-up comes from the host ECU, such as a certain sensor)

   * - Bus sleep
     - 总线不再需要任何通信(例如，CAN总线睡眠)(The bus no longer requires any communication, e.g., CAN bus sleep)

   * - Communication Channel
     - 确定通信模式(Determines the communication mode)

   * - Communication Mode
     - 通信模式决定了系统中允许的通信类型。(The communication mode determines the types of communication allowed in the system.)

       "full communication" = COMM_FULL_COMMUNICATION

       "no communication" = COMM_NO_COMMUNICATION

       "silent communication" = COMM_SILENT_COMMUNICATION

       注意： COMM_SILENT_COMMUNICATION 无法被用户直接请求，用于网络管理同步睡眠目的。(Note: COMM_SILENT_COMMUNICATION cannot be directly requested by the user and is used for network management synchronous sleep purposes)

   * - Fan-out
     - 相同的信息被发送到多个目的地/接收者。(The same information is sent to multiple destinations/recipients)

   * - Independent software component
     -      - 一个单独开发的软件组件，在ECU上执行一组连贯的功能，并且与其他软件应用程序的接口数量最少。例如，这可以是一个基础软件组件或应用软件组件。(A separately developed software component that performs a set of coherent functions on the ECU and has a minimal number of interfaces with other software applications. For example, this could be a basic software component or an application software component)

   * - Passive wake-up
     - 唤醒来自于另一个ECU，并通过(例如通过通信总线或唤醒线)传播到当前ECU(The wake-up comes from another ECU and is propagated to the current ECU, e.g., via a communication bus or a wake-up line)

   * - User
     - ECU状态管理器模块和通信管理器模块的请求者的概念。用户可以是BswM、可运行实体、SW-C或一组SW-C，它们作为指向ECU状态管理器模块和通信管理器模块的单个单元。(The concept of requesters for the ECU State Manager module and the Communication Manager module. A user can be BswM, a runnable entity, a SW-C, or a group of SW-Cs, which act as a single unit pointing to the ECU State Manager module and the Communication Manager module)

   * - User Request
     - 用户可以从ComM请求不同的通信模式(Users can request different communication modes from ComM)

   * - Managed channel
     - 由ECUC参数ComMManageReference引用的另一个通信通道，一个Managed通道只能被引用一次。(Another communication channel referenced by the ECUC parameter ComMManageReference; a Managed channel can only be referenced once)

   * - Managing channel
     - Managing 通道可以通过 ECU 参数 ComMManageReference 引用 1..n 个其他通道。(A Managing channel can reference 1..n other channels through the ECU parameter ComMManageReference)

简写(Abbreviation)
------------------------

.. list-table::
   :widths: 10 20 30
   :header-rows: 1
   :stub-columns: 1


   * - 简写(Abbreviation)
     - 全称(Full name)
     - 解释(Explain)

   * - API
     - Application Programming Interface
     - 应用程序接口(Application Programming Interface)

   * - BswM
     - Basic Software Manager
     - 基础软件管理模块(Basic Software Manager)

   * - BusSM
     - Bus State Manger
     - 与总线相关的状态管理模块(Bus-specific State Management Module)

   * - CanSM
     - Can State Manger
     - Can 总线状态管理模块(CAN Bus State Manager)

   * - DET
     - Default Error Tracer
     - 默认错误检测模块(Default Error Detection Module)

   * - NM
     - Network Management
     - 网络管理(Network Management)

   * - PDU
     - Protocol Data Unit
     - 协议数据单元(Protocol Data Unit)

   * - PN
     - Partial Network
     - 部分网络(Partial Network)

   * - PNC
     - Partial Network Cluster
     - 部分网络集群(Partial Network Cluster)

   * - ERA
     - External Request Array
     - 外部请求集合(External Request Array)

   * - EIRA
     - External and Internal Request Array
     - 外部和内部请求集合(External and Internal Request Array)

   * - ComM
     - Communication Manager
     - 通讯管理模块(Communication Manager)

   * - DCM
     - Diagnostic Communication Manager
     - 诊断通讯管理模块(Diagnostic Communication Manager)

   * - BusNm
     - Bus Network Management
     - 与总线相关的网络管理模块(Bus-specific Network Management Module)

   * - NvM
     - Non-Volatile Manager
     - 非易失性管理器(Non-Volatile Manager)

.. 缩写词英文全称中文解释


简介(Introduction)
========================


ComM(COM Manage，通信管理)模块是一个资源管理器，它封装了对基础通信服务的控制。ComM 模块控制与通信相关的基础软件模块，它收集来自通信请求者的总线通信访问请求，并进行协调。

The ComM (Communication Manager) module is a resource manager that encapsulates the control of basic communication services. The ComM module controls the basic software modules related to communication, collects bus communication access requests from communication requesters, and coordinates them.

.. figure:: /_static/参考手册(Module_Reference_Manual)/ComM/ComM在AUTOSAR中的位置.png
   :alt: ComM 在 AUTOSAR 中的位置(The Position of ComM in AUTOSAR)
   :align: center

   ComM 在 AUTOSAR 中的位置 (The Position of ComM in AUTOSAR)


ComM 模块的目的是：

The purpose of the ComM module is to:

   - 为用户简化总线通信栈的使用，包括简化的网络管理处理。

     Simplify the use of the bus communication stack for users, including simplified network management processing.

   - 协调一个ECU上多个独立软件组件的总线通信栈的可用性(允许发送和接收信号).

     Coordinate the availability of the bus communication stack (allowing signal transmission and receipt) for multiple independent software components on an ECU.

   - 提供一个 API 来禁用发送信号，以防止 ECU(主动地)唤醒通信总线。

     Provide an API to disable signal transmission, preventing the ECU from (actively) waking up the communication bus.

   - 通过为每个通道实现通道状态机来控制 ECU 的多个通信总线通道。

     Control multiple communication bus channels of the ECU by implementing a channel state machine for each channel.

   - 提供迫使 ECU 保持总线唤醒的“无通讯”模式的可能性。

     Provide the possibility of a "no communication" mode that forces the ECU to keep the bus awake.

   - 通过分配请求的通信模式所需的所有资源来简化资源管理。

     Simplify resource management by allocating all resources required for the requested communication mode.


功能描述(Functional Description)
==========================================
.. 本章节仅描述模块支持的功能大致情况，不宜做细致描述；更加细致的描述在配置章节，结合配置，从集成角度描述

公共特性(Public Features)
--------------------------------------------------

多核多分区功能(Multi-core and Multi-partition Features)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- 通过配置项 ComMChannelPartitionRef 定义 ComMChannel 的分区。并且 ComMChannel 被网络管理协议栈其他模块关联，作为其他模块的分区信息来源.

  The partition of ComMChannel is defined through the configuration item ComMChannelPartitionRef. And ComMChannel is associated with other modules of the network management protocol stack as a source of partition information for other modules.

- 通过配置项 ComMUserEcucPartitionRef 定义 ComMUser 的分区。通过把 ComMUser 的运行时变量设置在 GLOBAL 段，以支持不同分区的 User 请求.

  The partition of ComMUser is defined through the configuration item ComMUserEcucPartitionRef. By placing the runtime variables of ComMUser in the GLOBAL section, it supports User requests from different partitions.

- ComM 按分区配置为各个分区提供服务组件，每个分区上的服务组件向 SWC 提供该分区的 Channel 和 User 服务；全局范围的服务每个服务组件上都支持，如ComM_LimitECUToNoComMode.

  ComM is configured by partition to provide service components for each partition, and the service components on each partition provide Channel and User services for that partition to the SWC; services with global scope are supported on each service component, such as ComM_LimitECUToNoComMode.

- 每个ComMChannel有一个Mainfunction，运行在相应的分区

  Each ComMChannel has a MainFunction that runs in the corresponding partition.

.. only:: doc_pbs

   PBS功能(PBS Features)
   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

   ComM 支持 PNC 相关功能的多变体配置，具体支持多变体的配置项如下：

   ComM supports multi-variant configuration for PNC-related functions. The specific configuration items supporting multi-variant are:

   - ComMPncEnabled: 支持在不同变体中配置是否启用 PNC 功能。

     ComMPncEnabled: Supports enabling or disabling the PNC function in different variants.

   - ComMChannelPerPnc: 支持同一个 PNC 在不同变体中关联不同的通道。

     ComMChannelPerPnc: Supports associating the same PNC with different channels in different variants.

   - ComMUserPerPnc: 支持同一个 PNC 在不同变体中关联不同的 User。

     ComMUserPerPnc: Supports associating the same PNC with different Users in different variants.


Memmap功能(Memmap Features)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

MmemMap文件是动态的。存在 COMM_START_SEC_VAR_CLEARED_{{ n }}_UNSPECIFIED [#f1]_、COMM_STOP_SEC_VAR_CLEARED_{{ n }}_UNSPECIFIED [#f1]_、COMM_STOP_SEC_CONFIG_DATA_UNSPECIFIED、COMM_STOP_SEC_CODE、COMM_START_SEC_VAR_CLEARED_32、COMM_START_SEC_CONFIG_DATA_UNSPECIFIED、COMM_STOP_SEC_VAR_CLEARED_8、COMM_STOP_SEC_VAR_CLEARED_BOOLEAN、COMM_STOP_SEC_VAR_CLEARED_32、COMM_START_SEC_CONFIG_DATA_PTR、COMM_STOP_SEC_CONFIG_DATA_PTR、COMM_STOP_SEC_CONFIG_DATA_16、COMM_STOP_SEC_CONFIG_DATA_8、COMM_STOP_SEC_VAR_CLEARED_PTR、COMM_START_SEC_CONFIG_DATA_32、COMM_START_SEC_CONFIG_DATA_BOOLEAN、COMM_START_SEC_VAR_CLEARED_PTR、COMM_START_SEC_VAR_CLEARED_16、COMM_STOP_SEC_CONFIG_DATA_BOOLEAN、COMM_START_SEC_CONFIG_DATA_16、COMM_START_SEC_CONFIG_DATA_8、COMM_START_SEC_CODE、COMM_STOP_SEC_CONFIG_DATA_32、COMM_START_SEC_VAR_CLEARED_BOOLEAN、COMM_STOP_SEC_VAR_CLEARED_16、COMM_START_SEC_VAR_CLEARED_UNSPECIFIED、COMM_START_SEC_VAR_CLEARED_8、COMM_STOP_SEC_VAR_CLEARED_UNSPECIFIED.

The MemMap files are dynamic. There are COMM_START_SEC_VAR_CLEARED_{{ n }}_UNSPECIFIED、COMM_STOP_SEC_VAR_CLEARED_{{ n }}_UNSPECIFIED、COMM_STOP_SEC_CONFIG_DATA_UNSPECIFIED, COMM_STOP_SEC_CODE, COMM_START_SEC_VAR_CLEARED_32, COMM_START_SEC_CONFIG_DATA_UNSPECIFIED, COMM_STOP_SEC_VAR_CLEARED_8, COMM_STOP_SEC_VAR_CLEARED_BOOLEAN, COMM_STOP_SEC_VAR_CLEARED_32, COMM_START_SEC_CONFIG_DATA_PTR, COMM_STOP_SEC_CONFIG_DATA_PTR, COMM_STOP_SEC_CONFIG_DATA_16, COMM_STOP_SEC_CONFIG_DATA_8, COMM_STOP_SEC_VAR_CLEARED_PTR, COMM_START_SEC_CONFIG_DATA_32, COMM_START_SEC_CONFIG_DATA_BOOLEAN, COMM_START_SEC_VAR_CLEARED_PTR, COMM_START_SEC_VAR_CLEARED_16, COMM_STOP_SEC_CONFIG_DATA_BOOLEAN, COMM_START_SEC_CONFIG_DATA_16, COMM_START_SEC_CONFIG_DATA_8, COMM_START_SEC_CODE, COMM_STOP_SEC_CONFIG_DATA_32, COMM_START_SEC_VAR_CLEARED_BOOLEAN, COMM_STOP_SEC_VAR_CLEARED_16, COMM_START_SEC_VAR_CLEARED_UNSPECIFIED, COMM_START_SEC_VAR_CLEARED_8, and COMM_STOP_SEC_VAR_CLEARED_UNSPECIFIED.

.. rubric:: 说明

.. [#f1] n 为ComMChannel.ComMChannelPartitionRef配置名称。

独占区功能(Exclusive Area Features)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ComM 使用的临界区如下，这一部分在 Rte 模块中配置。

ComM uses the following critical sections, which are configured in the Rte module.

- ComM_Global

- Pnc

- UM

- CommunicationInhibition

- Channel

详见 "配置/临界区" 章节

refer to the "Configuration/Critical Sections" section for details.

模块特性(Module Features)
--------------------------------------------------

Channel 与 PNC 状态管理功能(Channel and PNC Status Management Function)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
AUTOSAR 中，通过 ComM 系统服务实现对通信状态的管理。用户上电唤醒时通过主动请求通信 FULL_COMMUNICATION 或被动唤醒通知，用户休眠时请求
NO_COMMUNICATION 释放通信，ComM 接收到请求后通过相应总线的 SM 模块和 NM 模块实现对总线通信状态的切换。用户无需再与各个通信总线的状态管理
模块和网络管理模块进行交互。一个用户可以对应多个通道和多个PNC。当用户请求 FULL_COMMUNICATION 来请求通信时，该用户对应的所有 channel 和
PNC 都需要切换为 FULL_COMMUNICATION 的状态。在发生被动唤醒时，例如由 ECUM 发出的唤醒请求或者由网络管理模块发出的重启通信请求，对应的
channel 和 PNC 需要切换为 FULL_COMMUNICATION的状态。ComM 为每个 channel 和每个 PNC 都提供一个独立的状态机。

In AUTOSAR, the management of communication status is implemented through the ComM system service. When a user powers on and wakes up, they actively request FULL_COMMUNICATION or receive a passive wake-up notification. When the user hibernates, they request NO_COMMUNICATION to release communication. After receiving the request, ComM switches the bus communication status through the SM module and NM module of the corresponding bus. Users no longer need to interact with the state management modules and network management modules of each communication bus.
A user can correspond to multiple channels and multiple PNCs. When a user requests communication via FULL_COMMUNICATION, all channels and PNCs corresponding to that user need to switch to the FULL_COMMUNICATION state. In case of passive wake-up, such as a wake-up request from EcuM or a request to restart communication from the network management module, the corresponding channels and PNCs need to switch to the FULL_COMMUNICATION state. ComM provides an independent state machine for each channel and each PNC.

ComM 模块实现了PNC(局域网络集群)管理功能，在 ComM 中可配置 PNC，并且该 PNC 可以被通道和用户所引用，每个 PNC 在总线上使用 NM Pnc Bit
Vector 中的专用位位置。如果节点上的本地 ComM 用户请求了 PNC，则该节点会将 NM Pnc Bit Vector 中的相应位设置为 1。如果不再请求 PNC，节
点将 NM Pnc Bit Vector 中的相应位设置为 0。Nm 模块通过 BusNm 收集并聚集 PNC 的 NM Pnc Bit Vector，传递给 ComM。ComM 通过信号的内容
，更新PNC状态机的状态。

The ComM module implements the PNC (Partial Network Cluster) management function. PNCs can be configured in ComM, and these PNCs can be referenced by channels and users. Each PNC uses a dedicated bit position in the NM Pnc Bit Vector on the bus. If a local ComM user on a node requests a PNC, the node sets the corresponding bit in the NM Pnc Bit Vector to 1. If the PNC is no longer requested, the node sets the corresponding bit in the NM Pnc Bit Vector to 0. The Nm module collects and aggregates the NM Pnc Bit Vectors of PNCs through BusNm and passes them to ComM. ComM updates the state of the PNC state machine based on the content of the signal.

PNC 可以设置为网关类型和非网关类型，网关类型主要用于当局域网连接到一个以上的通道时，需要进行协调，通道可以配置为 Active(主动)类型和
Passive(被动)类型，Passive 类型存在于当被动协调通道连接到多个 PNC 网关。 如果启用了 ComM 的 PNC 网关功能
(ComMPNCGatewayEnabled = true)可以将映射到此网关的 ComM 通道设置为主动或被动类型(COMM_GATEWAY_TYPE_ACTIVE 或
COMM_GATEWAY_TYPE_PASSIVE)。如果 ComM 通道映射到两个不同的 PNC 网关，则只有一个网关主动协调此通道，而另一个则被动协调。这意味着，PNC
网关始终映射到至少一个 ComM 通道类型为主动，并且可以映射到一个或多个 ComM 通道类型为被动。当 PNC 只要有一个 Active 通道收到 ERA 中为请求
，则 Passive 通道发送当前 PNC 为请求的 Nm Pdu；当前 Gateway 的 PNC 中所有 Active 通道收到 ERA 标识 PNC 为释放状态，发送当前 PNC 为
释放的 Nm Pdu；这种表现可以简单理解为 Gateway 从 Active 通道向 Passive 转发 ERA PNC信息。

PNCs can be set as gateway type or non-gateway type. The gateway type is mainly used for coordination when a local area network is connected to more than one channel. Channels can be configured as Active type or Passive type. The Passive type exists when a passively coordinated channel is connected to multiple PNC gateways.
If the PNC gateway function of ComM is enabled (ComMPNCGatewayEnabled = true), the ComM channels mapped to this gateway can be set as active or passive type (COMM_GATEWAY_TYPE_ACTIVE or COMM_GATEWAY_TYPE_PASSIVE). If a ComM channel is mapped to two different PNC gateways, only one gateway actively coordinates this channel, while the other coordinates it passively. This means that a PNC gateway is always mapped to at least one ComM channel of active type and can be mapped to one or more ComM channels of passive type.
When a PNC has at least one Active channel that receives a request in the ERA, the Passive channel sends an Nm Pdu indicating that the current PNC is requested; when all Active channels in the current Gateway's PNC receive the ERA identifier indicating the PNC is released, they send an Nm Pdu indicating the current PNC is released. This behavior can be simply understood as the Gateway forwarding ERA PNC information from the Active channel to the Passive channel.

Channel 状态机(Channel State Machine)
****************************************************
ComM 为每个通道都实现了一个状态机，ComM 通道有三个主要状态，分别为 COMM_NO_COMMUNICATION、COMM_SILENT_COMMUNICATION 和
COMM_FULL_COMMUNICATION，其中 COMM_SILENT_COMMUNICATION 状态用于网络管理内部状态同步，用户不可请求。COMM_NO_COMMUNICATION 内部包
含 COMM_NO_COM_NO_PENDING_REQUEST 和 COMM_NO_COM_REQUEST_PENDING 两个子状态，COMM_FULL_COMMUNICATION 内部包含
COMM_FULL_COM_NETWORK_REQUESTED 和 COMM_FULL_COM_READY_SLEEP两个子状态。ComM通道状态机如下图所示。

ComM implements a state machine for each channel. The ComM channel has three main states: COMM_NO_COMMUNICATION, COMM_SILENT_COMMUNICATION, and COMM_FULL_COMMUNICATION. The COMM_SILENT_COMMUNICATION state is used for internal network management state synchronization and cannot be requested by users.
COMM_NO_COMMUNICATION internally includes two substates: COMM_NO_COM_NO_PENDING_REQUEST and COMM_NO_COM_REQUEST_PENDING. COMM_FULL_COMMUNICATION internally includes two substates: COMM_FULL_COM_NETWORK_REQUESTED and COMM_FULL_COM_READY_SLEEP. The ComM channel state machine is shown in the figure below.

.. figure:: /_static/参考手册(Module_Reference_Manual)/ComM/ComM通道状态机.png
   :alt: ComM 通道状态机(ComM Channel State Machine)
   :align: center

   ComM 通道状态机 (ComM Channel State Machine)



PNC 状态机(PNC state machine)
***************************************
ComM 为每个 PNC(局域网集群)实现一个状态机，每个 PNC 都有其自己的状态，通过配置映射，PNC 的状态与 channel 的状态有关。ComM 用户可以请求
和释放 PNC，系统通道节点上所有 PNC 的状态通过网络管理报文进行交换。每个 PNC 在总线上使用网络管理报文中的 Pnc Bit Vector 中的专用位位置。
如果该节点上的本地 ComM 用户请求了 PNC，则该节点会将网络管理报文中 Pnc Bit Vector 中的相应位设置为 1。如果该 PNC 不再被请求，节点将网络
管理报文中 Pnc Bit Vector 中的相应位设置为 0。BusNm 收集网络管理报文中的 Pnc Bit Vector，传递给 Nm 模块，Nm 模块聚合接收到的 Pnc Bit
Vector 信息，并通过 ComM_Nm_UpdateEIRA/ComM_Nm_UpdateERA 提供给 ComM。

ComM implements a state machine for each PNC (Partial Network Cluster). Each PNC has its own state, and through configuration mapping, the state of a PNC is related to the state of the channel. ComM users can request and release PNCs. The states of all PNCs on the system channel nodes are exchanged through network management messages. Each PNC uses a dedicated bit position in the Pnc Bit Vector within the network management message on the bus. If a local ComM user on the node requests a PNC, the node sets the corresponding bit in the Pnc Bit Vector of the network management message to 1. If the PNC is no longer requested, the node sets the corresponding bit in the Pnc Bit Vector to 0. BusNm collects the Pnc Bit Vector from network management messages and passes it to the Nm module. The Nm module aggregates the received Pnc Bit Vector information and provides it to ComM through ComM_Nm_UpdateEIRA/ComM_Nm_UpdateERA.

在每个系统通道上，每个 PNC 在 Pnc Bit Vector 中使用相同的位位置。ComM 使用两种类型的位向量 EIRA 和 ERA 进行 PNC 状态信息交换。EIRA 体现
了当前节点与网络上其他节点对某一个 PNC 的请求与释放情况；EIRA 不区分物理通道，只针对不同的 PN，ERA 则是在网关节点才使用，用于表示不同的通道对
Pn 的外部请求。ComM PNC 有两个主要状态，分别为 COMM_PNC_NO_COMMUNICATION、COMM_PNC_FULL_COMMUNICATION。
COMM_PNC_FULL_COMMUNICATION 内部有 COMM_PNC_PREPARE_SLEEP，COMM_PNC_READY_SLEEP 和 COMM_PNC_REQUESTED三个子状态。
ComM PNC 的状态机如下图所示。

On each system channel, each PNC uses the same bit position in the Pnc Bit Vector. ComM uses two types of bit vectors, EIRA and ERA, for PNC state information exchange. EIRA reflects the request and release status of a specific PNC by the current node and other nodes on the network. EIRA does not distinguish between physical channels and is only for different PNs. ERA is used only in gateway nodes to represent external requests for PNs from different channels. ComM PNC has two main states: COMM_PNC_NO_COMMUNICATION and COMM_PNC_FULL_COMMUNICATION. COMM_PNC_FULL_COMMUNICATION internally includes three substates: COMM_PNC_PREPARE_SLEEP, COMM_PNC_READY_SLEEP, and COMM_PNC_REQUESTED. The ComM PNC state machine is shown in the figure below.

.. figure:: /_static/参考手册(Module_Reference_Manual)/ComM/ComMPNC状态机.png
   :alt: ComM PNC 状态机(ComM PNC State Machine)
   :align: center

   ComM PNC 状态机 (ComM PNC State Machine)



通信抑制(Communication suppression)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
通信抑制是 ComM 中的扩展功能，ComM 释放了功能抑制的接口与配置，功能抑制以通道为单位，各通道内的功能抑制相互独立。功能抑制分为唤醒抑制与无通信抑制。

Communication suppression is an extended feature in ComM. ComM provides function suppression interfaces and configurations. Function suppression operates on a per-channel basis, with suppression in each channel being independent. Function suppression is categorized into wake-up suppression and no-communication suppression.

唤醒抑制：表现为通道处于 COMM_NO_COMMUNICATION 或 COMM_SILENT_COMMUNICATION 状态时忽略 User 对通道的 FULL_COMMUNICATION 请求，但
通道的被动唤醒功能不受影响，当全局配置项打开的情况下，唤醒抑制可以通过API来控制。

Wake-up suppression: When a channel is in COMM_NO_COMMUNICATION or COMM_SILENT_COMMUNICATION state, it ignores user FULL_COMMUNICATION requests for that channel. However, the channel's passive wake-up capability remains unaffected. When the global configuration is enabled, wake-up suppression can be controlled via API.

NoCom 抑制：表现为限制通道切换到 COMM_FULL_COMMUNICATION 与 COMM_SILENT_COMMUNICATION 状态，当全局配置项打开的情况下，NoCom 抑制也
可以通过 API 来控制。

NoCom suppression: It prevents channels from switching to COMM_FULL_COMMUNICATION and COMM_SILENT_COMMUNICATION states. When the global configuration is enabled, NoCom suppression can also be controlled through API.

managed 通道与 managing 通道(Managed channel and managing channel)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
一个通道可以被配置为 managed 通道和 managing 通道，即被其他通道管理的通道和管理其他通道的通道。一个通道为 managed 通道还是 managing 通
道是由配置参数 ComMManageReference 来决定的，如果通道 1 通过配置项 ComMManageReference 引用了通道 2，那么通道 1 为 managed 通道，
通道 2 为 managing 通道。其中 managed 通道的 ComMNmVariant(配置参数)为 LIGHT， managing 通道的 ComMNmVariant 为 FULL。

A channel can be configured as either a managed channel or a managing channel, i.e., a channel managed by other channels or a channel that manages other channels. Whether a channel is a managed channel or a managing channel is determined by the configuration parameter ComMManageReference. If channel 1 references channel 2 through the ComMManageReference configuration item, then channel 1 is a managed channel and channel 2 is a managing channel. The ComMNmVariant (configuration parameter) for a managed channel is LIGHT, while for a managing channel it is FULL.

如果一个 managed 通道被用户主动或 ECUM 被动唤醒请求 FULL_COMMUNICATION ，那么它的 managing 通道也需要请求 FULL_COMMUNICATION。当一
个managing通道想要切换到 NO_COMMUNICATION 的时候，一定需要它的 managed 通道都没有请求 FULL_COMMUNICATION 时才能切换状态。

If a managed channel is requested for FULL_COMMUNICATION by an active user request or a passive wake-up from EcuM, its managing channel must also request FULL_COMMUNICATION. When a managing channel attempts to switch to NO_COMMUNICATION, it can only do so when none of its managed channels have pending FULL_COMMUNICATION requests.

偏差(Deviation)
--------------------------
.. 有序列表示例

#. 不支持 ComMNmVariant = SLAVE_ACTIVE | SLAVE_PASSIVE。

   ComMNmVariant = SLAVE_ACTIVE | SLAVE_PASSIVE is not supported.

   因为 ComM_BusSM_BusSleepMode 和 LinSM 模块在时序上有冲突 ，所以未实现，相关功能可用 ComMNmVariant = LIGHT 代替。

   This is not implemented due to timing conflicts between ComM_BusSM_BusSleepMode and the LinSM module. The related functionality can be replaced by using ComMNmVariant = LIGHT.

#. 不支持 ComMTMinFullComModeDuration。

   ComMTMinFullComModeDuration is not supported.

   因为 ComMTMinFullComModeDuration 用于防止 ComMNmVariant = LIGHT | NONE 的通道状态在 COMM_NO_COMMUNICATION 和
   COMM_FULL_COMMUNICATION 之间反复跳变，仅用于 LIGHT 通道可以通过 ComMLightTimeout 实现，NONE 通道不会切换到
   COMM_NO_COMMUNICATION，不需要使用 ComMTMinFullComModeDuration。

   ComMTMinFullComModeDuration is used to prevent channels with ComMNmVariant = LIGHT | NONE from repeatedly switching between COMM_NO_COMMUNICATION and COMM_FULL_COMMUNICATION. For LIGHT channels, this can be achieved through ComMLightTimeout. NONE channels do not switch to COMM_NO_COMMUNICATION, making ComMTMinFullComModeDuration unnecessary.

#. 不支持 ComM0PncVectorAvoidance。

   ComM0PncVectorAvoidance is not supported.

#. 不支持 Dynamic PNC-to-channel-mapping。

   Dynamic PNC-to-channel-mapping is not supported.

#. 不支持模块间版本一致性检查。

   Inter-module version consistency check is not supported.

扩展(Extension)
--------------------------------------

None


集成(Integration)
===========================

文件列表(File List)
-------------------------------

静态文件(Static Files)
~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 10 30
   :header-rows: 1

   * - 文件(File)
     - 描述(Description)

   * - ComM.h
     - ComM 外部接口实现头文件(ComM external interface implementation header file)

   * - ComM_BswM.h
     - ComM 为 BswM 提供的回调函数实现头文件(Header file for callback functions provided by ComM to BswM)

   * - ComM_Dcm.h
     - ComM 为 Dcm 提供的回调函数实现头文件(Header file for callback functions provided by ComM to Dcm)

   * - ComM_EcuM.h
     - ComM 为 EcuM 提供的回调函数实现头文件(Header file for callback functions provided by ComM to EcuM)

   * - ComM_Internal.h
     - ComM 内部实现公共头文件(ComM internal implementation common header file)

   * - ComM_Nm.h
     - ComM 为 Nm 提供的回调函数实现头文件(Header file for callback functions provided by ComM to Nm)

   * - ComM_Channel.h
     - ComM 通道实现头文件(ComM channel implementation header file)

   * - ComM_Pnc.h
     - ComM PNC 实现头文件(ComM PNC implementation header file)

   * - ComM_User.h
     - ComM 用户实现头文件(ComM user implementation header file)

   * - ComM_InternalSM.h
     - ComM Internal SM 实现头文件(ComM internal state machine implementation header file)

   * - ComM_Channel.c
     - ComM 通道实现源文件(ComM channel implementation source file)

   * - ComM_Pnc.c
     - ComM PNC 实现源文件(ComM PNC implementation source file)

   * - ComM_User.c
     - ComM 用户实现源文件(ComM user implementation source file)

   * - ComM_InternalSM.c
     - ComM Internal SM 实现源文件(ComM internal state machine implementation source file)


动态文件(Dynamic Files)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 10 30
   :header-rows: 1

   * - 文件(File)
     - 描述(Description)

   * - ComM_Cfg.h
     - ComM Pre-Compile 配置头文件(ComM pre-compile configuration header file)

   * - ComM_Cfg.c
     - ComM Pre-Compile 配置源文件(ComM pre-compile configuration source file)

   * - ComM_PBcfg.c
     - ComM Post-Build 配置源文件(ComM post-build configuration source file)


错误处理(Error Handling)
--------------------------------

开发错误(Development Errors)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. list-table::
   :widths: 20 10 30
   :header-rows: 1

   * - Error code
     - Value[hex]
     - Description

   * - COMM_E_UNINIT
     - 0x01
     - API service used without module initialization.

   * - COMM_E_WRONG_PARAMETERS
     - 0x02
     - API service used with wrong parameters.

   * - COMM_E_PARAM_POINTER
     - 0x03
     - API Service used with a null pointer.

   * - COMM_E_INVALID_PARTITION_CONTEXT
     - 0x05
     - API service used on wrong partitions.

   * - COMM_E_ALREADY_INITIALIZED
     - 0x06
     - Multiple calls to Initialization functions.

产品错误(Product Errors)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
None

运行时错误(Runtime Errors)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
None

接口描述(Interface Description)
======================================

.. 目前能够自动生成的有类型定义，普通函数，回调函数。
.. 有些模块的API来自多个头文件，需要自行裁剪合并
.. 引用接口描述。来自于code->doxygen->xml->rst
.. include:: ComM_h_api.rst
.. include:: ComM_BswM_h_api.rst
.. include:: ComM_Dcm_h_api.rst
.. include:: ComM_EcuM_h_api.rst
.. include:: ComM_Nm_h_api.rst

配置函数(Configuration Function)
----------------------------------------
.. 可选的章节，根据模块实际情况确定
.. 格式同提供的服务

ComM_MainFunction
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code::

   void ComM_MainFunction_<ComMChannel.ShortName>(void)

This function shall perform the processing of the AUTOSAR ComM activities that are not directly initiated by the calls
e.g. from the RTE. There shall be one dedicated Main Function for each channel of ComM.

**Sync/Async**
   Synchronous

**Reentrancy**
   Non Reentrant

**Return type**
   void


依赖的服务(Dependent Services)
-----------------------------------------

强制接口(Mandatory Interfaces)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. 可选的章节，根据模块实际情况确定

.. list-table::
   :widths: 10 5 30
   :header-rows: 1

   * - API Function
     - Header File
     - Description

   * - <Bus>SM_RequestComMode
     - <Bus>SM.h
     - Function to request a communication mode from the <Bus> State Manager.

   * - BswM_ComM_CurrentMode
     - BswM_ComM.h
     - Function called by ComM to indicate the current communication mode of a ComM channel.

   * - Dcm_ComM_FullComModeEntered
     - Dcm_ComM.h
     - This call informs the Dcm module about a ComM mode change to COMM_FULL_COMMUNICATION.

   * - Dcm_ComM_NoComModeEntered
     - Dcm_ComM.h
     - This call informs the Dcm module about a ComM mode change to COMM_NO_COMMUNICATION.

   * - Dcm_ComM_SilentComModeEntered
     - Dcm_ComM.h
     - This call informs the Dcm module about a ComM mode change to COMM_SILENT_COMMUNICATION.

   * - Nm_NetworkRelease
     - Nm.h
     - This function calls the <Bus>Nm_NetworkRelease bus specific function in case NmBusType is not set to NM_BUSNM_LOCALNM (e.g. CanNm_NetworkRelease function is called if channel is configured as CAN).

   * - Nm_NetworkRequest
     - Nm.h
     - This function calls the <Bus>Nm_NetworkRequest (e.g. CanNm_NetworkRequest function is called if channel is configured as CAN) function in case Nm BusType is not set to NM_BUSNM_LOCALNM.

   * - Nm_PassiveStartUp
     - Nm.h
     - This function calls the <Bus>Nm_PassiveStartUp function in case NmBusType is not set to NM_BUSNM_LOCALNM (e.g. CanNm_PassiveStartUp function is called for NM_BUSNM_CANNM)

可选接口(Optional Interfaces)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. 可选的章节，根据模块实际情况确定
.. 格式同强制接口

.. list-table::
   :widths: 10 5 30
   :header-rows: 1

   * - API Function
     - Header File
     - Description

   * - BswM_ComM_CurrentPNCMode
     - BswM_ComM.h
     - Function is called by ComM to indicate the current mode of the PNC.

   * - BswM_ComM_InitiateReset
     - BswM_ComM.h
     - Function is called by ComM to signal a shutdown.

   * - Det_ReportError
     - Det.h
     - Service to report development errors.

   * - Nm_UpdateIRA
     - Nm.h
     - Tndication by ComM of internal PNC requests. This is used to aggregate the internal PNC requests.

配置接口(Configuration Interfaces)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 10 5 30
   :header-rows: 1

   * - API Function
     - Header File
     - Description

   * - SchM_Enter_ComM_Global
     - SchM_ComM.h
     - Enter exclusive area Global.

   * - SchM_Exit_ComM_Global
     - SchM_ComM.h
     - Enter exclusive area Global.

   * - SchM_Enter_ComM_Pnc
     - SchM_ComM.h
     - Enter exclusive area Pnc.

   * - SchM_Exit_ComM_Pnc
     - SchM_ComM.h
     - Enter exclusive area Pnc.

   * - SchM_Enter_ComM_CommunicationInhibition
     - SchM_ComM.h
     - Enter exclusive area CommunicationInhibition.

   * - SchM_Exit_ComM_CommunicationInhibition
     - SchM_ComM.h
     - Enter exclusive area CommunicationInhibition.

   * - SchM_Enter_ComM_Channel
     - SchM_ComM.h
     - Enter exclusive area Channel.

   * - SchM_Exit_ComM_Channel
     - SchM_ComM.h
     - Enter exclusive area Channel.


配置(Configuration)
================================================================
.. 1. 配置建议以 **功能** 为导向，从 **集成** 的角度，挑重点，常用，典型配置举例讲解。示例中若需要依赖其他模块的配置，也可以截图描述，配置截图不局限于本模块。重点是功能导向，把一件事讲清楚
.. 2. 不必呈现所有容器，配置细节的属性，可能用户不太关心
.. 3. 配置项描述等信息，在工具界面上都能看到

通信抑制功能中对 NvM 的配置依赖(Configuration dependency on NvM in the communication suppression function)
-------------------------------------------------------------------------------------------------------------------
如果要启用 NvM 存储功能， **ComMGlobalNvMBlockDescriptor** 必须被配置，反之亦然。ComM 不会主动读写 NVRAM block，相关工作需要在工程集成
时完成。

To enable the NvM storage function, **ComMGlobalNvMBlockDescriptor** must be configured, and vice versa. ComM does not actively read from or write to NVRAM blocks; the related tasks must be completed during project integration.


ComM 提供 **ComM_InhibitionData** 和 **ComM_InhibitionDefault** 用于 **NvMRamBlockDataAddress** 和 **NvMRomBlockDataAddress** 的配置。
**NvMBlockHeaderInclude** 需要配置为 "ComM.h"。

ComM provides **ComM_InhibitionData** and **ComM_InhibitionDefault** for configuring **NvMRamBlockDataAddress** and **NvMRomBlockDataAddress**.
**NvMBlockHeaderInclude** must be configured as "ComM.h".

.. important::

   在 ComM_Init() 被调用之前， `ComMGlobalNvMBlockDescriptor` 对应的 NVRAM block 必须被读取完成。

   The NVRAM block corresponding to `ComMGlobalNvMBlockDescriptor` must be fully read before ComM_Init() is called.

   在 ComM_Deinit() 被调用之后，对应的 NVRAM block 需要被存储。

   The corresponding NVRAM block needs to be stored after ComM_Deinit() is called.

NVRAM block 的大小根据结构类型 **ComM_InhibitionType** 计算得出，成员布局如下：

The size of the NVRAM block is calculated based on the structure type **ComM_InhibitionType**, with the member layout as follows:

- ComM_InhibitionStatusType::EcuGroupClassification 1Byte
- uint16 InhibitCounter 2Byte
- ComM_InhibitionStatusType::InhibitionStatus[] COMM_CHANNEL_NUMBER * 1Byte

.. attention::

   计算结构体大小时要考虑结构体对齐，结构体大小和配置的通道数目有关。

   Structure alignment must be considered when calculating the structure size. The structure size depends on the number of configured channels.

多分区部署 Multi-partition(Deployment)
---------------------------------------------

配置项 **ComMEcucPartitionRef** 决定了 ComM 的 API 能够在哪些分区上使用，在单分区系统上不需要配置该参数。

The configuration item **ComMEcucPartitionRef** determines on which partitions the ComM API can be used. This parameter does not need to be configured in single-partition systems.

ComM 支持将通道和 User 分配到不同的分区，通过配置项 **ComMChannelPartitionRef** 和 **ComMUserEcucPartitionRef** 来实现。在多分区
系统中，所有通道和 User 都必须分配到特定分区。

ComM supports assigning channels and Users to different partitions through the configuration items **ComMChannelPartitionRef** and **ComMUserEcucPartitionRef**. In multi-partition systems, all channels and Users must be assigned to specific partitions.



.. important::

   ComM_Init() 和 ComM_Deinit() 需要为每一个 **ComMEcucPartitionRef** 中配置的分区调用。

   ComM_Init() and ComM_Deinit() must be called for each partition configured in **ComMEcucPartitionRef**.

与特定通道有关的 API 仅能在通道被分配的分区上使用：

APIs related to specific channels can only be used in the partitions to which those channels are assigned:

- ComM_PreventWakeUp
- ComM_LimitChannelToNoComMode
- ComM_GetInhibitionStatus
- ComM_Nm_NetworkStartIndication
- ComM_Nm_NetworkMode
- ComM_Nm_PrepareBusSleepMode
- ComM_Nm_BusSleepMode
- ComM_Nm_RestartIndication
- ComM_Nm_UpdateERA
- ComM_DCM_ActiveDiagnostic
- ComM_DCM_InactiveDiagnostic
- ComM_EcuM_WakeUpIndication
- ComM_CommunicationAllowed
- ComM_BusSM_ModeIndication

与特定 User 有关的 API 仅能在 User 被分配的分区上使用：

APIs related to specific Users can only be used in the partitions to which those Users are assigned:

- ComM_RequestComMode
- ComM_GetMaxComMode
- ComM_GetRequestedComMode
- ComM_GetCurrentComMode
- ComM_GetCurrentPNCComMode

其余 API 仅能在 **ComMEcucPartitionRef** 中配置的分区中使用。

The remaining APIs can only be used in the partitions configured in **ComMEcucPartitionRef**.

临界区(Critical Section)
--------------------------------------

ComM 使用的临界区如下，推荐的配置如下，这一部分在 Rte 模块中配置。

The critical sections used by ComM and their recommended configurations are listed below. This configuration is done in the Rte module.

 + ComM_Global

   - 多核场景使用 ``OS_SPINLOCK``

     Use ``OS_SPINLOCK`` for multi-core scenarios

   - 单核多分区场景使用 ``ALL_INTERRUPT_BLOCKING``

     Use ``ALL_INTERRUPT_BLOCKING`` for single-core multi-partition scenarios

   - 其他场景使用 ``NONE``

     Use ``NONE`` for other scenarios

 + Pnc，如果不使用 Pnc 功能，配置为 ``NONE``，否则

   Pnc: Configure as ``NONE`` if Pnc functionality is not used; otherwise:

   - 多核场景使用 ``OS_SPINLOCK``

     Use ``OS_SPINLOCK`` for multi-core scenarios

   - 单核场景使用 ``ALL_INTERRUPT_BLOCKING``

     Use ``ALL_INTERRUPT_BLOCKING`` for single-core scenarios

 - CommunicationInhibition，如果不使用通信抑制功能，配置为 ``NONE``，否则

   CommunicationInhibition: Configure as ``NONE`` if the communication inhibition function is not used; otherwise:

   - 多核场景使用 ``OS_SPINLOCK``

     Use ``OS_SPINLOCK`` for multi-core scenarios

   - 单核场景使用 ``ALL_INTERRUPT_BLOCKING``

     Use ``ALL_INTERRUPT_BLOCKING`` for single-core scenarios

 - Channel，配置为 ``ALL_INTERRUPT_BLOCKING``

   Channel: Configure as ``ALL_INTERRUPT_BLOCKING``

Rte_ComM_Types.h文件生成 Generation of Rte_ComM_Types.h file
---------------------------------------------------------------------

请参考《普华基础软件_参考手册_ORIENTAIS Configurator_V2_使用指南.pdf》的3.6.3章节服务封装使用步骤内容。

Please refer to Section 3.6.3 "Service Encapsulation Usage Steps" in the document *"ORIENTAIS_Configurator_V2.2_User_Manual.pdf"*.

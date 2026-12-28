==========
SecOC
==========

1 术语与简写 (Terms and Abbreviations)
==============================================================================

1.1 术语 (Terms)
------------------------------------

.. list-table::
    :header-rows: 1

    * - 术语(Term)
      - 解释(Explanation)
    * - Data ID
      - 标识受保护的 IPDU(Identify protected IPDUs)
    * - 新鲜值(Freshness value)
      - 一直累加的整数(An integer that keeps accumulating)
    * - 密钥(Key)
      - 参与加解密计算(Participate in encryption and decryption calculations)
    * - MAC
      - 消息认证码(Message Authentication Code)

1.2 简写 (Abbreviations)
----------------------------------------------------

.. list-table::
    :header-rows: 1

    * - 简写(Abbreviation)
      - 全称(Full name)
      - 解释(Explanation)
    * - SWC
      - Software Component
      - 应用层软件组件(Application layer software components)
    * - BSW
      - Basic Software
      - 基础软件层(Basic software layer)
    * - CryIf
      - Crypto Interface
      - 加密驱动抽象接口(Cryptographic driver abstraction interface)
    * - Csm
      - Crypto Service Manager
      - 加密服务管理(Crypto service management)
    * - FvM
      - Freshness Value Manager
      - 新鲜值管理(Freshness value management)
    * - SecOC
      - Secure Onboard Communication
      - 车载安全通信(Secure Onboard Communication)

2 简介 (Introduction)
================================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------------

本集成手册用于指导客户进行 SecOC 集成，文档主要包括： SWC 配置、BSW 配置、测试代码集成及常见问题调试。由于各项目的需求不同，集成示例不会针对于特定的商业项目做详细讲解。

This integration manual is intended to guide customers in SecOC integration. The document mainly includes: SWC configuration, BSW configuration, test code integration, and common issue debugging. Due to the different requirements of various projects, the integration examples will not provide detailed explanations for specific commercial projects.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
--------------------------------------------------------------------------------------------------------------------------

介绍协议栈各模块的功能

Introduce the functions of each module in the protocol stack.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - Crypto_62
      - 驱动程序，操作 HSM 硬件，或实现软件加密算法。(Drivers, operating HSM hardware, or implementing software encryption algorithms.)
    * - CryIf
      - Csm 访问不同加密驱动的接口抽象层。(Csm accesses the interface abstraction layer of different cryptographic drivers.)
    * - Csm
      - 提供加解密服务。(Provide encryption and decryption services.)
    * - KeyM
      - 管理密钥与证书。(Manage keys and certificates.)
    * - FvM
      - 为 SecOC 提供一个永远累加的整数。(Provide an always-incrementing integer for SecOC.)
    * - SecOC
      - 通过加密协议栈实现安全通信。(Implement secure communication through the encryption protocol stack.)

2.3 集成介绍 (Introduction to Integration)
----------------------------------------------------------------------------------------

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_201.png
    :align: center

SecOC 集成有 3 个关键步骤：

The SecOC integration has 3 key steps:


1.在 BSW 工具配置 SecOC。涉及导出服务封装文件、导入萃取文件、生成配置代码；

1.Configure SecOC in the BSW tool. This involves exporting service encapsulation files, importing extraction files, and generating configuration code;

2.在 SWC 工具连接端口。涉及导入应用组件，导入服务组件，导出萃取文件；

2.Connect ports in the SWC tool. This involves importing application components, importing service components, and exporting extraction files;

3.编译 BSW 基础软件、SWC 应用软件、配置代码生成可执行文件。

3.Compile the BSW basic software, SWC application software, and configuration code to generate an executable file.



3 SecOC 配置及代码生成 (SecOC Configuration and Code Generation)
====================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------------

SecOC 的集成分为两种方式：若具备 SWC 工具的使用权限，可参照 SecOC SWC 配置章节进行相应操作；反之，则请参照 SecOC BSW 配置章节完成。

The integration of SecOC is divided into two approaches: if you have access to the SWC tool, you can perform the corresponding operations according to the SecOC SWC configuration chapter; otherwise, please complete it according to the SecOC BSW configuration chapter.


3.2 协议栈 SWC 配置 (Protocol Stack SWC Configuration)
----------------------------------------------------------------------------------------------------------------

3.2.1 需求文件导入或服务组件导入 (Import of requirement documents or service components)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

可在 BSW 工具通过右键具体模块单独更新服务组件文件，也可为所有模块一起更新。

In the BSW tool, you can update service component files individually by right-clicking on a specific module, or update them all together for all modules.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_202.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_203.png
    :align: center

在 ORIENTAIS SWC Builder 主界面上方，左键单击 Import arxml 按钮，导入服务组件.arxml。

On the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the service component.arxml.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_101.png
    :align: center

3.2.2 应用组件导入与生成 (Application Component Import and Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS SWC Builder 主界面上方，左键单击 Import arxml 按钮，导入应用组件.arxml。

On the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the application component.arxml.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_102.png
    :align: center

3.2.3 连接应用组件、SecOC 组件端口 (Connect application components and SecOC component ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 Composition component 连接应用组件端口与 SecOC 组件端口。如下图，将 SecOC 组件的 FreshnessManagement、VerificationStatusNotification 端口分别与 SecOCApp 应用组件的 FreshnessManagement、VerificationStatusIndication 端口连接。

In the Composition component, connect the application component ports with the SecOC component ports. As shown in the figure below, connect the FreshnessManagement and VerificationStatusNotification ports of the SecOC component to the FreshnessManagement and VerificationStatusIndication ports of the SecOCApp application component, respectively.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_103.png
    :align: center

可点击 Auto Connect 按钮，自动批量连接应用组件与 SecOC 组件端口。关于自动连接的规则，可参考 SWC Builder 用户手册。

You can click the Auto Connect button to automatically connect the application component and SecOC component ports in batches. For the rules of automatic connection, refer to the SWC Builder User Manual.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_200.png
    :align: center

3.2.4 Arxml文件导出 (Export of Arxml Files)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

将组件拖至 EcuInstance 栏后，右键点击 ECU，并选择 Create EcuExtract 选项。

After dragging the component to the EcuInstance column, right-click the ECU and select the Create EcuExtract option.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_104.png
    :align: center

3.2.5 Os-Rte 同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.5.1 Arxml 文件导入 (Arxml File Import)
******************************************************************************************

在 ORIENTAIS Stuido 主界面左方，选择 MCU 芯片，右键单击弹出菜单，选择 Import 选项中的 Import EcuExtract File 选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Import EcuExtract File option under Import.

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_105.png
    :align: center

右键单击 Rte 模块，选择 Open With Rte Editor，并选择 Synchronize Ecu Extract 将萃取文件内容同步至 BSW 工程内。

Right-click the Rte module, select Open With Rte Editor, and choose Synchronize Ecu Extract to synchronize the extracted file content into the BSW project.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_106.png
    :align: center

3.2.5.2 Rte-Os 同步 (Rte-Os synchronization)
**********************************************************************************************

在 ORIENTAIS Stuido 主界面左方，选择 MCU 芯片，右键单击弹出菜单，选择 Configure 选项中的 Synchronized Rte/IRte-Os 选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Synchronized Rte/IRte-Os option under Configure.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_107.png
    :align: center

选择 OS 模块，在 OsIsr 和 OsTask 中根据实际需求修改堆栈大小和任务优先级。

Select the OS module, and modify the stack size and task priority in OsIsr and OsTask according to actual requirements.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_108.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_109.png
    :align: center

3.2.6 协议栈 BSW 配置 (Protocol Stack BSW Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

模块的具体配置详细介绍，参见下表内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in the table below.


.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 参考文档及其章节(Reference documents and their chapters)
    * - Crypto
      - Crypto_62_参考手册(Crypto_62_Reference_Manual)
    * - CryIf
      - CryIf_参考手册(CryIf_Reference_Manual)
    * - Csm
      - Csm_参考手册(Csm_Reference_Manual)
    * - KeyM
      - KeyM_参考手册(KeyM_Reference_Manual)
    * - FvM
      - FvM_参考手册(FvM_Reference_Manual)
    * - SecOC
      - SecOC_参考手册(SecOC_Reference_Manual)

3.3 协议栈 BSW 配置 (Protocol Stack BSW Configuration)
------------------------------------------------------------------------------------------------------------------

参考本文档 3.2.6 节。

Refer to Section 3.2.6 of this document.


3.3.1 IRte-Os 同步 (IRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

参考本文档 3.2.5 节。

Refer to Section .2.5 of this document.


3.4 驱动配置 (Drive Configuration)
--------------------------------------------------------------------------

无。

None.


3.5 配置代码生成 (Configure code generation)
--------------------------------------------------------------------------------------------

3.5.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS Stuido 主界面左方，右键单击 CRYPTO 弹出 Validate All 和 Generate All。

On the left side of the ORIENTAIS Stuido main interface, right-click CRYPTO to pop up Validate All and Generate All.

左键单击 Validate All 对加密栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

Left-click Validate All to validate the configuration options of the encryption stack. If there is no error prompt information, the validation is passed. If there is error information, please modify it according to the error prompt.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_112.png
    :align: center

参考上述描述单独校验 SecOC 模块。

Refer to the above description to separately verify the SecOC module.


左键单击 Generate All 生成配置文件。Console 窗口输出生成的配置文件信息。

Left-click Generate All to generate the configuration file. The Console window outputs the generated configuration file information.

注：编译时如果出现相关符号未定义，则还需重新生成 RTE。

Note: If undefined symbols occur during compilation, the RTE also needs to be regenerated.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_113.png
    :align: center

参考上述描述单独为 SecOC 模块生成配置文件。

Referring to the above description, generate a configuration file separately for the SecOC module.


将 ORIENTAIS Studio 切换到 Resource 模式，即可查看生成的配置文件。

Switch ORIENTAIS Studio to Resource mode to view the generated configuration file.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_114.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
====================================================================================================================================================

对于集成过程中，SecOC 特殊要求和用户经常出现的问题，归类总结形成 SecOC 集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

During the integration process, special requirements for SecOC and common user issues are categorized and summarized to form a SecOC integration constraint checklist. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 初始化顺序从低到高，各模块初始化顺序分别为：Crypto_62_Init，CryIf_Init，Csm_Init，KeyM_Init，SecOC_Init，CDD_FVM_Init。(The initialization sequence goes from low to high, with the initialization order of each module as follows: Crypto_62_Init, CryIf_Init, Csm_Init, KeyM_Init, SecOC_Init, CDD_FVM_Init.)
    * - 2
      - 周期函数(Periodic function)
      - Crypto_62_MainFunction，Csm_MainFunction，KeyM_MainFunction，SecOC_MainFunctionTx，SecOC_MainFunctionRx，CDD_FVM_MainFunctionMaster( 多主多重 )需要被周期性调度。(Crypto_62_MainFunction，Csm_MainFunction，KeyM_MainFunction，SecOC_MainFunctionTx，SecOC_MainFunctionRx，CDD_FVM_MainFunctionMaster( 多主多重 )需要被周期性调度。 (- Crypto_62_MainFunction, Csm_MainFunction, KeyM_MainFunction, SecOC_MainFunctionTx, SecOC_MainFunctionRx, CDD_FVM_MainFunctionMaster (multi-master multi-redundant) need to be scheduled periodically.))
    * - 3
      - 栈(Stack)
      - 根据 SecOC 相关模块所在 OS 任务，需分配足够栈空间。(According to the OS task where the SecOC related modules are located, sufficient stack space needs to be allocated.)
    * - 4
      - 头文件(Header file)
      - 添加 SecOC 相关代码之后，用户需更新集成开发工具中的头文件路径。(After adding the SecOC-related code, users need to update the header file paths in the integrated development tool.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

SecOC 调度集成步骤如下：

The steps for SecOC scheduling integration are as follows:

1.SecOC 调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.For SecOC scheduling integration, it is necessary to investigate and implement the issues listed in the integration constraint checklist one by one to avoid errors during integration.

2.编译链接代码，将生成的 elf 文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


.. code-block:: c

    /* 位于 EcuM_Callout_Stubs.c, 初始化 Crypto_62、CryIf、Csm、SecOC、FVM（Located in EcuM_Callout_Stubs.c; initializes Crypto_62, CryIf, Csm, SecOC, and FVM） * /
    void EcuM_AL_DriverInitBswM(uint8 drvInitIdx)
    {
        const EcuM_GenBSWPbCfgType * pbCfg = EcuM_ConfigPtr->modulePBCfg;
        if (EcuMDriverInitListBswM_0 == drvInitIdx)
        {
            ...
            
            Crypto_62_Init(pbCfg->crypto_62Bsw0Item15PbCfg);
            CryIf_Init(pbCfg->cryIfBsw0Item16PbCfg);
            Csm_Init(pbCfg->csmBsw0Item17PbCfg);
            SecOC_Init(pbCfg->secOCBsw0Item18PbCfg);
            CDD_FVM_Init(pbCfg->cDD_FVMBsw0Item19PbCfg);
            
            ...
        }
    }

    /* 位于 BswM_Ext.c, 执行启动流程时执行（Located in BswM_Ext.c; it is executed during the startup procedure） * /
    void UserCallout_NvM_ReadAll(void)
    {
        uint16 ReadAllCircle = 0;
        uint16 Init_ReadALL_Timeout = READ_ALL_INIT_TIME;
        NvM_RequestResultType InitNvMReadAllStatus = NVM_REQ_NOT_OK;

        NvM_ReadAll();
        do
        {
            ReadAllCircle++;

            /* 为保证读效率，需严格按照如下顺序调用（To ensure reading efficiency, they must be called strictly in the following order） */
            NvM_MainFunction();
            Fee_MainFunction();
            Fls_17_Dmu_MainFunction();

            NvM_GetErrorStatus(0,&InitNvMReadAllStatus);
            if(Init_ReadALL_Timeout < ReadAllCircle)
                break;
        }while(InitNvMReadAllStatus == NVM_REQ_PENDING);
    }

    /* 位于 BswM_Ext.c, 执行休眠流程时执行（Located in BswM_Ext.c; it is executed during the sleep procedure） * /
    void UserCallout_NvM_WriteAll(void)
    {
        uint16 WriteAllCircle = 0u;
        uint16 Init_WriteALL_Timeout = WRITE_ALL_INIT_TIME;
        NvM_RequestResultType InitNvMWriteAllStatus = NVM_REQ_NOT_OK;

        Dem_Shutdown();
        NvM_WriteAll();
        do
        {
            WriteAllCircle++;

            /* 为保证写效率，需严格按照如下顺序调用（To ensure writing efficiency, they must be called strictly in the following order） */
            NvM_MainFunction();
            Fee_MainFunction();
            Fls_17_Dmu_MainFunction();

            NvM_GetErrorStatus(0,&InitNvMWriteAllStatus);
            if(Init_WriteALL_Timeout < WriteAllCircle)
                break;
        }while(NVM_REQ_PENDING == InitNvMWriteAllStatus);
    }

    /* 位于 Rte.c, 周期调度 NvM_MainFunction（Located in Rte.c; NvM_MainFunction is scheduled cyclically） * /
    TASK(iSoft_Auto_OsTask_5ms)
    {
        EventMaskType eventMask;
        while (1) 
        {
            (void)WaitEvent(iSoft_Auto_OsEvent_5ms_0);
            GetEvent(iSoft_Auto_OsTask_5ms, &eventMask);

            (void)ClearEvent(eventMask);
            
            if ((eventMask &  iSoft_Auto_OsEvent_5ms_0) != 0U )
            {
                (void)NvM_MainFunction();
            }
        }
    }

    /* 位于 Rte.c, 周期调度 SecOC_MainFunctionRx、SecOC_MainFunctionTx、Crypto_62_MainFunction、Csm_MainFunction（Located in Rte.c; periodically schedules SecOC_MainFunctionRx, SecOC_MainFunctionTx, Crypto_62_MainFunction, and Csm_MainFunction） */
    TASK(iSoft_Auto_OsTask_10ms_BSW)
    {
        EventMaskType eventMask;
        while (1) 
        {
            (void)WaitEvent(iSoft_Auto_OsEvent_10ms_0);
            GetEvent(iSoft_Auto_OsTask_10ms, &eventMask);

            (void)ClearEvent(eventMask);
            
            ...
            
            if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
            {
                SecOC_MainFunctionRx();
            }

            /* Position:10 */
            if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
            {
                SecOC_MainFunctionTx();
            }

            /* Position:11 */
            if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
            {
                Crypto_62_MainFunction();
            }

            /* Position:12 */
            if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
            {
                Csm_MainFunction();
            }
            
            ...
        }
    }
    
    /* 位于 Rte.c, 周期调度 RE_SendSec，以 5s 为周期发送 0x3E0 CAN 安全消息（Located in Rte.c; it periodically schedules RE_SendSec to send the 0x3E0 CAN security message every 5 seconds） */
    TASK(iSoft_Auto_OsTask_5000ms)
    {
        EventMaskType eventMask;
        while (1)
        {
            (void)WaitEvent(iSoft_Auto_OsEvent_5000ms_0);
            (void)GetEvent(iSoft_Auto_OsTask_5000ms, &eventMask);

            (void)ClearEvent(eventMask);
            
            if ((eventMask &  iSoft_Auto_OsEvent_5000ms_0) != 0U )
            {
                (void)RE_SendSec();
            }
        }
    }
    
    /* 位于 Rte_SecOC.c，SecOC 调用该函数获取接收方向新鲜值，用于验证收到的安全消息（Located in Rte_SecOC.c; SecOC calls this function to obtain the receive-direction freshness value, which is used to verify received secure messages） */
    Std_ReturnType Rte_Call_FreshnessManagement_GetRxFreshness_SecOC(uint16 freshnessValueId, const SecOC_FreshnessArrayType truncatedFreshnessValue, uint32 truncatedFreshnessValueLength, uint16 authVerifyAttempts, SecOC_FreshnessArrayType freshnessValue, uint32* freshnessValueLength)
    {
        RE_GetRxFv(freshnessValueId, truncatedFreshnessValue, truncatedFreshnessValueLength, authVerifyAttempts, freshnessValue, freshnessValueLength); 
    }
    
    /* 位于 Rte_SecOC.c，SecOC 通过调用该函数将验证结果通知给 SWC（Located in Rte_SecOC.c; SecOC calls this function to notify the SWC of the verification result） */
    Std_ReturnType Rte_Call_VerificationStatusNotification_VerifyStatus_SecOC(const SecOC_VerificationStatusType* verificationStatus)
    {
        RE_VerificationStatus(verificationStatus);
    }
    
    /* 位于 Rte_SecOC.c，SecOC 调用该函数获取发送方向新鲜值，用于对原始数据进行认证（Located in Rte_SecOC.c; SecOC calls this function to obtain the transmit-direction freshness value, which is used to authenticate the original data） */
    Std_ReturnType Rte_Call_FreshnessManagement_GetTxFreshness_SecOC(uint16 freshnessValueId, SecOC_FreshnessArrayType freshnessValue, uint32* freshnessValueLength)
    {
        RE_GetTxFv(freshnessValueId, freshnessValue, freshnessValueLength);
    }

    /* 位于 Rte_SecOC.c，SecOC 调用该函数通知 SWC 已成功发送安全消息（Located in Rte_SecOC.c; SecOC calls this function to notify the SWC that the secure message has been successfully sent） */
    Std_ReturnType Rte_Call_FreshnessManagement_SPduTxConfirmation_SecOC(uint16 freshnessValueId)
    {
        RE_TxConfirmation(freshnessValueId); 
    }

    /* 位于 SecOCApp.c，最终被 SecOC 调用，返回接收方向新鲜值（Located in SecOCApp.c; it is ultimately called by SecOC and returns the receive-direction freshness value） */
    Std_ReturnType RE_GetRxFv(
    uint16                         freshnessValueId,
    const SecOC_FreshnessArrayType truncatedFreshnessValue,
    uint32                         truncatedFreshnessValueLength,
    uint16                         authVerifyAttempts,
    SecOC_FreshnessArrayType       freshnessValue,
    uint32*                        freshnessValueLength)
    {
        // 从 FvM 获取接收方向新鲜值（Obtain the receive-direction freshness value from FvM）
        return CDD_FVM_GetRxFreshness(
            freshnessValueId,
            truncatedFreshnessValue,
            truncatedFreshnessValueLength,
            authVerifyAttempts,
            freshnessValue,
            freshnessValueLength);
    }
    
    /* 位于 SecOCApp.c，最终被 SecOC 调用，返回发送方向新鲜值（Located in SecOCApp.c; it is ultimately called by SecOC and returns the transmit-direction freshness value） */
    Std_ReturnType RE_GetTxFv(uint16 freshnessValueId, SecOC_FreshnessArrayType freshnessValue, uint32* freshnessValueLength)
    {
        // 从 FvM 获取发送方向新鲜值（Obtain the transmit-direction freshness value from FvM）
        return CDD_FVM_GetTxFreshness(freshnessValueId, freshnessValue, freshnessValueLength);
    }
    
    /* 位于 SecOCApp.c，最终被 SecOC 调用，通知已成功发送安全消息（Located in SecOCApp.c; it is ultimately called by SecOC to notify that the secure message has been successfully sent） */
    Std_ReturnType RE_TxConfirmation(uint16 freshnessValueId)
    {
        // 通知 FvM 累加发送方向新鲜值（Notify FvM to increment the transmit-direction freshness value）
        (void)CDD_FVM_SPduTxConfirmation(freshnessValueId);
    }
    
    /* 位于 SecOCApp.c，最终被 SecOC 调用，通知对收到的安全消息的验证结果（Located in SecOCApp.c; ultimately called by SecOC to notify the verification result of received secure messages） */
    Std_ReturnType RE_VerificationStatus(const SecOC_VerificationStatusType* verificationStatus)
    {
        return E_OK;
    }
    
    /* 位于 SecOCApp.c，被 RTE 周期性调用，以 0x3E0 CAN 消息周期对外发送安全消息（Located in SecOCApp.c; it is called periodically by the RTE to send secure messages externally at the 0x3E0 CAN message period） */
    void RE_SendSec(void)
    {
        static uint64 data = 0;

        Com_SendSignal(CAN1_Tx_0x3E0_Sig_1_U48_CAN1_Tx_0x3E0_SecOC, &data);
        
        data++;
    }

5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

根据集成，开发板会以 5s 为周期对外发送安全消息：

Based on the integration, the development board will send safety messages externally at a cycle of 5s:



.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_130.png
    :align: center

红框部分 6 个字节是原始数据，绿框部分 2 个字节是新鲜值，蓝框部分是 MAC。

The 6 bytes in the red box are the original data, the 2 bytes in the green box are the freshness value, and the blue box is the MAC.


1.对开发板发送一条安全消息

1.Send a secure message to the development board.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_131.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_132.png
    :align: center    

SecOC 验证安全消息后，从安全消息中提取原始消息传递给 COM 模块。注： Rte_COMCbk_CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC 是因为收到 0x3E0 消息调用。   

After SecOC verifies the security message, it extracts the original message from the security message and passes it to the COM module. Note: Rte_COMCbk_CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC is called because the 0x3E0 message is received.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_133.png
    :align: center 

SecOC 将对安全消息的验证结果传递给 RE_VerificationStatus 函数，verificationStatus 值为 0(SECOC_VERIFICATIONSUCCESS)，表示成功验证安全消息。

SecOC passes the verification result of the security message to the RE_VerificationStatus function. A verificationStatus value of 0 (SECOC_VERIFICATIONSUCCESS) indicates that the security message has been successfully verified.



2.对开发板发送一条过时安全消息

2.Send an outdated security message to the development board.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_134.png
    :align: center

之前对开发板发送的安全消息新鲜值为 0x37，本次发送的安全消息的新鲜值为 0x31。

The freshness value of the security message previously sent to the development board was 0x37, and the freshness value of the security message sent this time is 0x31.


程序流没有进入 Rte_COMCbk_CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC。

The program flow did not enter Rte_COMCbk_CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_135.png
    :align: center

SecOC 将对安全消息的验证结果传递给 RE_VerificationStatus 函数，verificationStatus 值为 2(SECOC_FRESHNESSFAILURE)，表示消息不新鲜。

SecOC passes the verification result of the security message to the RE_VerificationStatus function, with a verificationStatus value of 2 (SECOC_FRESHNESSFAILURE), indicating that the message is not fresh.



3.对开发板发送一条新鲜安全消息，但在 UDE 中修改 MAC，模拟通信双方的 MAC 计算不匹配。

3.Send a fresh security message to the development board, but modify the MAC in the UDE to simulate a mismatch in MAC calculation between the communicating parties.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_136.png
    :align: center

本次发送的安全消息的新鲜值为 0x40。

The freshness value of the security message sent this time is 0x40.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_137.png
    :align: center

在 Crypto_VerifyCmac 函数中修改开发板计算的 MAC： macValue 局部变量就是开发板通过 Crypto_GenerateCmac_Aes 函数计算出来的 MAC。

Modify the MAC calculated by the development board in the Crypto_VerifyCmac function: the local variable macValue is the MAC calculated by the development board through the Crypto_GenerateCmac_Aes function.


程序流没有进入 Rte_COMCbk_CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC。

The program flow did not enter Rte_COMCbk_CAN1_Rx_0x2E0_Sig_1_U48_CAN1_Rx_0x2E0_SecOC.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_138.png
    :align: center

SecOC 将对安全消息的验证结果传递给 RE_VerificationStatus 函数，verificationStatus 值为 1(SECOC_VERIFICATIONFAILURE)，表示验证失败。

SecOC passes the verification result of the security message to the RE_VerificationStatus function, and the verificationStatus value is 1 (SECOC_VERIFICATIONFAILURE), indicating verification failure.



6 问题调试指导 (Problem Debugging Guide)
================================================================================

6.1 在总线上看不到安全消息 (There are no secure messages on the bus)
--------------------------------------------------------------------------------------------------------------------------------------------

如果在总线上没有安全消息，则可以通过以下时序图确认是哪一级的调用出现了问题。

If there are no security messages on the bus, the following sequence diagram can be used to determine which level of the call has a problem.

注意：①、②、③用于复用时序。

Note: ①, ②, and ③ are used for reusing timing sequences.

6.1.1 Com( IF PDU ) -> CanIf 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_210.png
    :align: center

1.Com 调用 PduR_ComTransmit 触发认证流程;

1.Com calls PduR_ComTransmit to trigger the authentication process;

2.SecOC 在 Mainfunction 中进行认证;

2.SecOC performs authentication in Mainfunction;

3.SecOC 认证完成后，调用 PudR_SecOCTransmit 触发发送流程;

3.After the SecOC certification is completed, call PudR_SecOCTransmit to trigger the transmission process;

4.CanIf 调用 PduR_CanIfTxConfirmation 触发通知流程。

4.CanIf Calls PduR_CanIfTxConfirmation triggers the notification process.


6.1.2 Com( IF PDU ) -> CanTp
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_211.png
    :align: center

1.Com 调用 PduR_ComTransmit 触发认证流程;

1.Com calls PduR_ComTransmit to trigger the authentication process;

2.SecOC 在 Mainfunction 中进行认证;

2.SecOC performs authentication in Mainfunction;

3.SecOC 认证完成后，调用 PudR_SecOCTransmit 触发发送流程;

3.After the SecOC certification is completed, call PudR_SecOCTransmit to trigger the transmission process;

4.CanTp 通过 ③ 将数据发送到总线;

4.CanTp sends data to the bus through ③;

5.CanTp 调用 PduR_CanTpTxConfirmation 触发通知流程。

5.CanTp calls PduR_CanTpTxConfirmation to trigger the notification process.


6.1.2 Com( TP PDU ) -> CanTp
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_212.png
    :align: center

1.Com 调用 PduR_ComTransmit 触发认证流程;

1.Com calls PduR_ComTransmit to trigger the authentication process;

2.SecOC 通过 PduR_SecOCTpCopyTxData 将所有待认证数据拷贝到 SecOC;

2.SecOC copies all data to be authenticated to SecOC via PduR_SecOCTpCopyTxData;

3.SecOC 在 Mainfunction 中进行认证;

3.SecOC performs authentication in Mainfunction;

4.SecOC 认证完成后，调用 PudR_SecOCTransmit 触发发送流程;

4.After the SecOC certification is completed, call PudR_SecOCTransmit to trigger the transmission process;

5.CanTp 通过 ③ 将数据发送到总线;

5.CanTp sends data to the bus through ③;

6.CanTp 调用 PduR_CanTpTxConfirmation 触发通知流程。

6.CanTp calls PduR_CanTpTxConfirmation to trigger the notification process.

6.2 swc 收不到原始消息(swc cannot receive the original message)
----------------------------------------------------------------------------------------------------------------------------

如果应用收不到原始消息，则可以通过以下时序图确认是哪一级的调用出现了问题。

If the application cannot receive the original message, the following sequence diagram can be used to determine which level of the call has a problem.

注意：①、②、③用于复用时序。

Note: ①, ②, and ③ are used for reusing timing sequences.

6.2.1 CanIf -> Com( IF PDU ) 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_213.png
    :align: center

1.CanIf 调用 PduR_CanIfRxIndication 触发验证流程;

1.CanIf calls PduR_CanIfRxIndication to trigger the validation process;

2.SecOC 在 Mainfunction 中进行验证;

2.SecOC performs verification in Mainfunction;

3.SecOC 验证完成后，调用 PduR_SecOCIfRxIndication 将原始数据传递给 Com.

3.After SecOC verification is complete, call PduR_SecOCIfRxIndication to pass the original data to Com.

6.2.2 CanTp -> Com( IF PDU ) 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_214.png
    :align: center

1.CanTp 调用 PduR_CanTpStartOfReception 触发验证流程;

1.CanTp calls PduR_CanTpStartOfReception to trigger the validation process;

2.CanTp 调用 PduR_CanTpCopyRxData 将完整数据传递给 SecOC;

2.CanTp calls PduR_CanTpCopyRxData to pass the complete data to SecOC;

3.SecOC 在 Mainfunction 中进行验证;

3.SecOC performs verification in Mainfunction;

4.SecOC 验证完成后，调用 PduR_SecOCIfRxIndication 将原始数据传递给 Com。

4.After SecOC verification is complete, call PduR_SecOCIfRxIndication to pass the original data to Com.


6.2.3 CanTp -> Com( TP PDU ) 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/SecOC/image_215.png
    :align: center

1.CanTp 调用 PduR_CanTpStartOfReception 触发验证流程;

1.CanTp calls PduR_CanTpStartOfReception to trigger the validation process;

2.PduR 调用 Com_StartOfReception  触发 Com 的接收流程;

2.PduR calls Com_StartOfReception to trigger Com's reception process;

3.CanTp 调用 PduR_CanTpCopyRxData 将完整数据传递给 SecOC;

3.CanTp calls PduR_CanTpCopyRxData to pass the complete data to SecOC;

4.SecOC 在 Mainfunction 中进行验证;

4.SecOC performs verification in Mainfunction;

5.SecOC 验证完成后，调用 PduR_SecOCTpCopyRxData 将原始数据传递给 Com.

5.After SecOC verification is complete, call PduR_SecOCTpCopyRxData to pass the original data to Com.


6.3 收发双方 MAC 不匹 (MAC mismatch between sender and receiver)
--------------------------------------------------------------------------------------------------------------------------------

1.确认 data id、截断 MAC 尺寸、完整新鲜值的尺寸、截断新鲜值的尺寸、双方所用算法、密钥是否匹配

1.Confirm the data ID, truncated MAC size, full freshness value size, truncated freshness value size, algorithms used by both parties, and whether the keys match

2.确认新鲜值是否同步( 多计数器 )

2.Confirm whether the freshness values are synchronized (multiple counters)

3.利用三方工具、算法验证是哪一方的 MAC 计算有问题

3.Use third-party tools and algorithms to verify which party has an issue with MAC calculation



附录 A - IRTE 集成 (Appendix A - IRTE Integration)
====================================================================================================

在集成 IRTE 的情况下，应用组件与服务组件端口未连接，所以需要我们手动在 IRTE 生成的函数中调用应用组件的 runnable，或直接调用 FvM 的接口。 

In the case of integrating IRTE, the ports of the application component and the service component are not connected, so we need to manually call the runnable of the application component in the function generated by IRTE, or directly call the interface of FvM.


.. code-block:: c

    /* 位于 Rte_SecOC.c，SecOC 调用该函数获取接收方向新鲜值，用于验证收到的安全消息（Located in Rte_SecOC.c; SecOC calls this function to obtain the receive-direction freshness value, which is used to verify received secure messages） */
    Std_ReturnType Rte_Call_FreshnessManagement_GetRxFreshness(
        uint16 freshnessValueId,
        const uint8 * truncatedFreshnessValue,
        uint32 truncatedFreshnessValueLength,
        uint16 authVerifyAttempts,
        uint8 * freshnessValue,
        uint32 * freshnessValueLength
    )
    {
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_FreshnessManagement_GetRxFreshness>
        */
        
        return CDD_FVM_GetRxFreshness(
            freshnessValueId,
            truncatedFreshnessValue,
            truncatedFreshnessValueLength,
            authVerifyAttempts,
            freshnessValue,
            freshnessValueLength);
            
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    /* 位于 Rte_SecOC.c，SecOC 调用该函数获取发送方向新鲜值，用于对原始数据进行认证（Located in Rte_SecOC.c; SecOC calls this function to obtain the transmit-direction freshness value, which is used to authenticate the original data） */
    Std_ReturnType Rte_Call_FreshnessManagement_GetTxFreshness(
        uint16 freshnessValueId,
        uint8 * freshnessValue,
        uint32 * freshnessValueLength
    )
    {
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_FreshnessManagement_GetTxFreshness>
        */
        
        return CDD_FVM_GetTxFreshness(freshnessValueId, freshnessValue, freshnessValueLength);
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    /* 位于 Rte_SecOC.c，SecOC 调用该函数通知 FvM 已成功发送安全消息（Located in Rte_SecOC.c; SecOC calls this function to notify FvM that the secure message has been successfully sent） */
    Std_ReturnType Rte_Call_FreshnessManagement_SPduTxConfirmation(uint16 freshnessValueId)
    {
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_FreshnessManagement_SPduTxConfirmation>
        */
        
        (void)CDD_FVM_SPduTxConfirmation(freshnessValueId);
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }

    /* 位于 Rte_SecOC.c，SecOC 通过调用该函数将验证结果通知给 SWC（Located in Rte_SecOC.c; SecOC notifies the SWC of the verification result by calling this function） */
    Std_ReturnType Rte_Call_VerificationStatusNotification_VerifyStatus(const SecOC_VerificationStatusType * verificationStatus)
    {
        /** DO NOT CHANGE THIS COMMENT!
        * <USERBLOCK Rte_Call_VerificationStatusNotification_VerifyStatus>
        */
        
        return E_OK;
        
        /** DO NOT CHANGE THIS COMMENT!
        * </USERBLOCK>
        */
    }










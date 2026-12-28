============
Memory
============

1 术语与简写 (Terms and Abbreviations)
============================================================================

1.1 术语 (Terms)
--------------------------------

.. list-table::
    :header-rows: 1

    * - 术语(Term)
      - 解释(Explanation)
    * - FLASH
      - 一种存储介质(A storage medium)
    * - EEPROM
      - 一种存储介质(A storage medium)
    * - 块(block)
      - 一片内存(A piece of memory)
    * - pending
      - 模块内部状态，正在执行某件任务(Internal state of the module, currently executing a certain task)

1.2 简写 (Abbreviations)
------------------------------------------------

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
    * - NvM
      - Non-Volatile RAM Manager
      - 非易失性内存管理(Non-volatile RAM management)
    * - MemIf
      - Memory abstraction Interface
      - 存储器抽象接口(Memory abstraction interface)
    * - Dcm
      - Diagnostic Communication Manager
      - 诊断通信管理器(Diagnostic Communication Manager)
    * - Fee
      - Flash EEPROM Emulation
      - Flash EEPROM 仿真(Flash EEPROM emulation)
    * - Ea
      - EEPROM Abstraction
      - EEPROM 抽象(EEPROM abstraction)
    * - Eep
      - EEPROM Driver
      - EEPROM 驱动(EEPROM driver)
    * - BndM
      - Bulk Non-Volatile Data Manager
      - 大容量非易失数据管理器(Bulk non-volatile data manager)
    * - MemAcc
      - Memory Access
      - 内存访问(Memory access)

2 简介 (Introduction)
==========================================

2.1 文档简介 (Document Introduction)
------------------------------------------------------------------------

本集成手册用于指导客户进行存储栈集成，文档主要包括的内容为：SWC 配置、BSW 配置、测试代码集成及常见问题调试。由于各项目的需求不同，集成示例不会针对于特定的商业项目做详细讲解。

This integration manual is used to guide customers in storage stack integration. The document mainly includes: SWC configuration, BSW configuration, test code integration, and common issue debugging. Due to the different requirements of each project, the integration examples will not provide detailed explanations for specific commercial projects.


2.2 协议栈模块介绍 (Introduction to Protocol Stack Modules)
----------------------------------------------------------------------------------------------------------------------

介绍协议栈各模块的功能

Introduce the functions of each module in the protocol stack.


.. list-table::
    :header-rows: 1

    * - 模块名(Module name)
      - 功能(Features)
    * - NvM
      - 屏蔽底层存储介质的差异，为上层软件组件和基础软件模块提供统一的数据持久化服务。(Shield the differences in underlying storage media and provide unified data persistence services for upper-layer software components and basic software modules.)
    * - MemIf
      - 屏蔽存储介质接口的差异，为 NvM 提供标准化接口。(Shield the differences in storage medium interfaces and provide a standardized interface for NvM.)
    * - Fee_62
      - 在 Flash 存储介质的基础上提供类似 EEPROM 按字节读写能力。(Provide byte-level read and write capabilities similar to EEPROM on the basis of Flash storage media.)
    * - Ea
      - 屏蔽不同 EEPROM 芯片的硬件差异，提供标准化的存储访问接口。(Shield the hardware differences of different EEPROM chips and provide a standardized storage access interface.)
    * - Eep_62
      - 驱动程序，提供 EEPROM 存储操作接口。(Driver program, providing EEPROM storage operation interface.)
    * - BndM
      - 提供大容量数据存储服务。(Provide large-capacity data storage services.)
    * - MemAcc
      - 提供基于地址的接口，实现对不同类型存储设备的统一访问。(Provide address-based interfaces to enable unified access to different types of storage devices.)

2.3 集成介绍 (Introduction to Integration)
------------------------------------------------------------------------------------

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_201.png
    :align: center

集成存储栈有 3 个关键步骤：

The integrated storage stack has 3 key steps:


1.在 BSW 工具配置存储栈。涉及导出服务封装文件、导入萃取文件、生成配置代码；

1.Configure the storage stack in the BSW tool. This involves exporting service encapsulation files, importing extraction files, and generating configuration code;

2.在 SWC 工具连接端口。涉及导入应用组件，导入服务组件，导出萃取文件；

2.Connect ports in the SWC tool. This involves importing application components, importing service components, and exporting extraction files;

3.编译 BSW 基础软件、SWC 应用软件、配置代码生成可执行文件。

3.Compile the BSW basic software, SWC application software, and configuration code to generate an executable file.



3 存储栈配置及代码生成 (Storage stack configuration and code generation)
================================================================================================================================================

3.1 集成方式说明 (Description of Integration Methods)
----------------------------------------------------------------------------------------------------------

存储栈的集成分为两种方式：若具备 SWC 工具的使用权限，可参照存储栈 SWC 配置章节进行相应操作；反之，则请参照存储栈 BSW 配置章节完成。

The integration of the storage stack is divided into two approaches: if you have access to the SWC tool, you can perform the corresponding operations according to the Storage Stack SWC Configuration chapter; otherwise, please complete it according to the Storage Stack BSW Configuration chapter.


3.2 协议栈 SWC 配置 (Protocol Stack SWC Configuration)
-----------------------------------------------------------------------------------------------------------

3.2.1 需求文件导入或服务组件导入 (Import of requirement documents or service components)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

可在 BSW 工具通过右键具体模块单独更新服务组件文件，也可为所有模块一起更新。

In the BSW tool, you can update service component files individually by right-clicking on a specific module, or update them all together for all modules.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_202.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_203.png
    :align: center

在 ORIENTAIS SWC Builder 主界面上方，左键单击 Import arxml 按钮，导入服务组件.arxml。

On the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the service component.arxml.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_101.png
    :align: center

3.2.2 应用组件导入与生成 (Application Component Import and Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS SWC Builder 主界面上方，左键单击 Import arxml 按钮，导入应用组件.arxml。

On the main interface of ORIENTAIS SWC Builder, left-click the Import arxml button to import the application component.arxml.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_102.png
    :align: center

3.2.3 连接应用组件、NvM 组件端口 (Connecting application components and NvM component ports)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 Composition component 连接应用组件端口与 NvM 组件端口。如下图，将 NvM 组件的 PS_NvMBlock_UserBlock_Native_32、PS_NvMBlock_UserBlock_Dataset_32 端口分别与 DcmApp 应用组件的 PS_NvMBlock_UserBlock_Native_32、PS_NvMBlock_UserBlock_Dataset_32 端口连接。

In the Composition component, connect the application component ports with the NvM component ports. As shown in the figure below, connect the PS_NvMBlock_UserBlock_Native_32 and PS_NvMBlock_UserBlock_Dataset_32 ports of the NvM component to the PS_NvMBlock_UserBlock_Native_32 and PS_NvMBlock_UserBlock_Dataset_32 ports of the DcmApp application component, respectively.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_103.png
    :align: center

可点击 Auto Connect 按钮，自动批量连接应用组件与 NvM 组件端口。关于自动连接的规则，可参考 SWC Builder 用户手册。

Click the Auto Connect button to automatically connect application component ports to NvM component ports in batches. For rules on automatic connection, refer to the SWC Builder User Manual.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_200.png
    :align: center

3.2.4 Arxml文件导出 (Export of Arxml Files)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

将组件拖至 EcuInstance 栏后，右键点击 ECU，并选择 Create EcuExtract 选项。

After dragging the component to the EcuInstance column, right-click the ECU and select the Create EcuExtract option.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_104.jpg
    :align: center

3.2.5 Os-Rte 同步 (Os-Rte Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

3.2.5.1 Arxml 文件导入 (Arxml File Import)
************************************************************************************

在 ORIENTAIS Stuido 主界面左方，选择 MCU 芯片，单击右键弹出菜单，选择 Import 选项中的 Import EcuExtract File 选项。

On the left side of the ORIENTAIS Studio main interface, select the MCU chip, right-click to bring up the menu, and choose the Import EcuExtract File option under Import.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_105.jpg
    :align: center

右键点击 Rte 模块，选择 Open With Rte Editor，并选择 Synchronize Ecu Extract 将萃取文件内容同步至 BSW 工程内。

Right-click the Rte module, select Open With Rte Editor, and choose Synchronize Ecu Extract to synchronize the extracted file content into the BSW project.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_106.jpg
    :align: center

3.2.5.2 Rte-Os 同步 (Rte-Os synchronization)
****************************************************************************************

在 ORIENTAIS Stuido 主界面左方，选择 MCU 芯片，单击右键弹出菜单，选择 Configure 选项中的 Synchronized Rte/IRte-Os 选项。

On the left side of the ORIENTAIS Stuido main interface, select the MCU chip, right-click to bring up the menu, and choose the Synchronized Rte/IRte-Os option under Configure.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_107.jpg
    :align: center

选择 OS 模块，在 OsIsr 和 OsTask 中根据实际需求修改堆栈大小和任务优先级。

Select the OS module, and modify the stack size and task priority in OsIsr and OsTask according to actual requirements.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_108.png
    :align: center

.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_109.png
    :align: center

3.2.6 协议栈 BSW 配置 (Protocol Stack BSW Configuration)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

模块的具体配置详细介绍，参见下表内各模块配置参考文档。

For detailed information on the specific configuration of modules, refer to the configuration reference documents for each module in the table below.


.. list-table::
    :header-rows: 1

    * - 模块(Module)
      - 参考文档及其章节(Reference documents and their chapters)
    * - NvM
      - NvM_参考手册(NvM_Reference_Manual)
    * - MemIf
      - MemIf_参考手册(MemIf_Reference_Manual)
    * - Fee_62
      - Fee_62_参考手册(Fee_62_Reference_Manual)
    * - Ea
      - Ea_参考手册(Ea_Reference_Manual)
    * - Eep_62
      - Eep_62_参考手册(Eep_62_Reference_Manual)
    * - BndM
      - BndM_参考手册(BndM_Reference_Manual)
    * - MemAcc
      - MemAcc_参考手册(MemAcc_Reference_Manual)

3.3 协议栈 BSW 配置 (Protocol Stack BSW Configuration)
------------------------------------------------------------------------------------------------------------

参考本文档 3.2.6 节。

Refer to Section 3.2.6 of this document.


3.3.1 IRte-Os 同步 (IRte-Os Synchronization)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

参考本文档 3.2.5 节。

Refer to Section 3.2.5 of this document.


3.4 驱动配置 (Drive Configuration)
--------------------------------------------------------------------

无。

None.


3.5 配置代码生成 (Configure code generation)
----------------------------------------------------------------------------------------

3.5.1 代码生成 (Code Generation)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ORIENTAIS Stuido 主界面左方，右键单击 MEM 弹出 Validate All 和 Generate All 菜单。

On the left side of the ORIENTAIS Studio main interface, right-click MEM to pop up the Validate All and Generate All menus.

左键单击 Validate All 对存储栈各配置选项进行校验，没有错误提示信息即校验通过。若有错误信息，请按照错误提示修改。

Left-click Validate All to validate the configuration options of the storage stack. If there are no error messages, the validation is passed. If there are error messages, please modify according to the error prompts.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_112.png
    :align: center

左键单击 Generate All 生成配置文件。Console 窗口输出生成的配置文件信息。

Left-click Generate All to generate the configuration file. The Console window outputs the generated configuration file information.

注：编译时如果出现相关符号未定义，则还需重新生成 RTE。

Note: If undefined symbols occur during compilation, the RTE also needs to be regenerated.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_113.png
    :align: center

将 ORIENTAIS Studio 切换到 Resource 模式，即可查看生成的配置文件。

Switch ORIENTAIS Studio to Resource mode to view the generated configuration file.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_114.png
    :align: center

4 协议栈代码集成注意事项 (Precautions for Protocol Stack Code Integration)
====================================================================================================================================================

对于集成过程中，存储栈特殊要求和用户经常出现的问题，归类总结形成存储栈集成约束清单。用户需逐一排查表中的约束项，以避免集成问题出现。

For special requirements of the storage stack during the integration process and issues frequently encountered by users, categorize and summarize them to form a storage stack integration constraint checklist. Users need to check the constraint items in the table one by one to avoid integration problems.


.. list-table::
    :header-rows: 1

    * - 编号(Number)
      - 类别(Category)
      - 约束限制(Constraint limitations)
    * - 1
      - 初始化(Initialization)
      - 初始化顺序从低到高，以 Flash 举例，各模块初始化顺序分别为：Fls_17_Dmu_Init，Fee_Init，NvM_Init。(The initialization order is from low to high. Taking Flash as an example, the initialization order of each module is: Fls_17_Dmu_Init, Fee_Init, NvM_Init.)
    * - 2
      - 周期函数(Periodic function)
      - 以 Flash 举例，Fls_17_Dmu_MainFunction，Fee_MainFunction，NvM_MainFunction 需要被周期性调度。(Taking Flash as an example, Fls_17_Dmu_MainFunction, Fee_MainFunction, and NvM_MainFunction need to be scheduled periodically.)
    * - 3
      - 栈(Stack)
      - 根据存储模块所在 OS 任务，需分配足够栈空间。(According to the OS task where the storage module resides, sufficient stack space needs to be allocated.)
    * - 4
      - 头文件(Header file)
      - 添加存储栈代码之后，用户需更新集成开发工具中的头文件路径。调用存储栈 API 的源文件，需包含存储栈的头文件。(After adding the storage stack code, users need to update the header file paths in the integrated development tool. Source files that call the storage stack API need to include the header files of the storage stack.)

5 协议栈调度及测试代码集成 (Protocol Stack Scheduling and Test Code Integration)
================================================================================================================================================================

5.1 测试代码集成 (Test Code Integration)
--------------------------------------------------------------------------------

存储栈调度集成步骤如下：

The steps for storage stack scheduling integration are as follows:

1.存储栈调度集成，需要逐一排查并实现集成约束清单所罗列的问题，以避免集成出现差错。

1.For storage stack scheduling integration, it is necessary to investigate and implement the issues listed in the integration constraint checklist one by one to avoid errors during integration.

2.编译链接代码，将生成的 elf 文件烧写进芯片。

2.Compile and link the code, and flash the generated elf file into the chip.


.. code-block:: c

    /* 位于 EcuM_Callout_Stubs.c, 初始化 Fls（Located in EcuM_Callout_Stubs.c; initializes Fls） * /
    void EcuM_AL_DriverInitOne(void)
    {
        Fls_17_Dmu_Init(&Dem_Config);
    }

    /* 位于 EcuM_Callout_Stubs.c, 初始化 Fee_62、NvM（Located in EcuM_Callout_Stubs.c; initializes Fee_62 and NvM） * /
    void EcuM_AL_DriverInitBswM(uint8 drvInitIdx)
    {
        const EcuM_GenBSWPbCfgType * pbCfg = EcuM_ConfigPtr->modulePBCfg;
        if (EcuMDriverInitListBswM_0 == drvInitIdx)
        {
            ...
            
            Fee_Init(pbCfg->fee_62Bsw0Item8PbCfg);
            NvM_Init(pbCfg->nvMBsw0Item9PbCfg);
            
            ...
        }
    }

    /* 位于 BswM_Ext.c, 执行启动流程时执行（Located in BswM_Ext.c; executed during the startup procedure） * /
    void UserCallout_NvM_ReadAll(void)
    {
        uint16 ReadAllCircle = 0;
        uint16 Init_ReadALL_Timeout = READ_ALL_INIT_TIME;
        NvM_RequestResultType InitNvMReadAllStatus = NVM_REQ_NOT_OK;

        NvM_ReadAll();
        do
        {
            ReadAllCircle++;

            /* 为保证读效率，需严格按照如下顺序调用（To ensure read efficiency, the calls must be made strictly in the following order） */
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

    /* 位于 Rte.c, 周期调度 Fee_MainFunction、Fls_17_Dmu_MainFunction（Located in Rte.c; periodically schedules Fee_MainFunction and Fls_17_Dmu_MainFunction） */
    TASK(iSoft_Auto_OsTask_10ms)
    {
        EventMaskType eventMask;
        while (1) 
        {
            (void)WaitEvent(iSoft_Auto_OsEvent_10ms_0);
            GetEvent(iSoft_Auto_OsTask_10ms, &eventMask);

            (void)ClearEvent(eventMask);
            
            if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
            {
                Fee_MainFunction();
            }

            if ((eventMask &  iSoft_Auto_OsEvent_10ms_BSW_0) != 0U )
            {
                Fls_17_Dmu_MainFunction();
            }
        }
    }

    /* 位于 DcmApp.c（Located in DcmApp.c） */
    unsigned int Ctrl = 0;
    unsigned char Read[32] = {0};
    unsigned char Write[32] = {0};

    void Runnable_Write_Read_NvmBlock(void)
    {
        if(Ctrl == 10)
        {
            Rte_Call_PS_NvMBlock_UserBlock_Native_32_WriteBlock(Write);
        }
        else if(Ctrl == 11)
        {
            Rte_Call_PS_NvMBlock_UserBlock_Native_32_ReadBlock(Read);
        }

        if(Ctrl == 20)
        {
            Rte_Call_PS_NvMBlock_UserBlock_Native_32_WritePRAMBlock();
        }
        else if(Ctrl == 21)
        {
            Rte_Call_PS_NvMBlock_UserBlock_Native_32_ReadPRAMBlock();
        }
    }


5.2 验证结果 (Verification Results)
----------------------------------------------------------------------

Rte_nvDataInterface_NvMBlock_UserBlock_Native_32_nvData_NvMBlock_UserBlock_Native_32_1_DEFAULT 是 NvMBlock_UserBlock_Native_32 块的永久内存，
根据集成，通过修改 Ctrl 变量的值控制数据的读写，验证结果如下：

Rte_nvDataInterface_NvMBlock_UserBlock_Native_32_nvData_NvMBlock_UserBlock_Native_32_1_DEFAULT is the permanent memory of the NvMBlock_UserBlock_Native_32 block.
According to the integration, the reading and writing of data are controlled by modifying the value of the Ctrl variable, and the verification results are as follows:

1.写 Write 数组

1.Write array


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_130.png
    :align: center

2.将数据读取到 Read 数组

2.Read the data into the Read array


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_131.png
    :align: center

3.将数据读取到永久内存

3.Read data into persistent memory


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_132.png
    :align: center

4.临时修改永久内存的值为 4、5、6，并通过写永久内存接口写 Flash

4.Temporarily change the values of permanent memory to 4, 5, 6, and write to Flash through the write permanent memory interface.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_133.png
    :align: center

5.将数据读取到 Read 数组

5.Read the data into the Read array


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_134.png
    :align: center

6 问题调试指导 (Problem Debugging Guide)
================================================================================

6.1 数据流 (Data Flow)
--------------------------------------------

如果读取出来的数据一直是旧值，可通过下方写流程判断是在哪个模块出现了问题，导致写存储失败。

If the data read out remains the old value, you can determine which module has a problem through the write process below, causing the write storage to fail.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_135.png
    :align: center

如果读取出来的数据一直是旧值，也可通过下方读流程判断是在哪个模块出现了问题，导致没有读取到最新值。

If the data read always returns old values, you can also use the read process below to determine which module has a problem, causing the latest value not to be read.


.. figure:: ../../_static/集成手册(Integration_Instruction_Manual)/Memory/image_136.png
    :align: center

6.2 上电读取出来的是旧值 (The value read at power-on is the old value)
--------------------------------------------------------------------------------------------------------------------------------------------

需确认在调用 NvM_WriteAll 前，是否有将永久内存中的值修改为最新值。

It is necessary to confirm whether the values in the permanent memory have been updated to the latest values before calling NvM_WriteAll.

注：NvM_WriteBlock 接口并不会修改永久内存中的值，永久内存需由存储栈的用户手动修改。

Note: The NvM_WriteBlock interface does not modify the values in the permanent memory; the permanent memory must be manually modified by the user of the storage stack.


1.确认是否有未改块勾选 NvMSelectBlockForReadAll 配置

1.Confirm whether there are unmodified blocks with the NvMSelectBlockForReadAll configuration checked.


    若未勾选，则实际从未从存储介质读取数据，需由调用 NvM_ReadBlock 获取数据。
    

    If not checked, data is actually never read from the storage medium, and the data needs to be obtained by calling NvM_ReadBlock.

2.确认是否有为该块勾选 NvMSelectBlockForWriteAll 配置

2.Confirm whether the NvMSelectBlockForWriteAll configuration is checked for this block.


    若未勾选，则下电流程不会将该块最新数据写入到存储介质中。
    

    If not checked, the power-off process will not write the latest data of this block to the storage medium.

3.是否有调用 NvM_SetRamBlockStatus 

3.Is NvM_SetRamBlockStatus called?


    在修改永久内存后，需调用该接口标识数据已更改，这样在下电时，才会将该块的数据写入到存储介质中。

    After modifying the persistent memory, this interface needs to be called to indicate that the data has changed, so that the data of this block will be written to the storage medium when the power is off.

6.3 因需求变化修改了块大小 ，导致读写异常 (The block size was modified due to requirement changes, resulting in abnormal read and write operations)
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

确认是否只修改了 NvMNvBlockLength，没有同步修改 Fee/Ea 块的大小，并重新生成了 FEE/EA 配置代码

Confirm whether only NvMNvBlockLength was modified without synchronously modifying the size of the Fee/Ea block, and whether the FEE/EA configuration code was regenerated.


    建议以 mapping 的方式修改对应 Fee/Ea 块的大小。

    It is recommended to modify the size of the corresponding Fee/Ea block in a mapping manner.

6.4 最初集成存储栈时，存储栈行为异常，内部一直是 pending 状态 (When the storage stack was initially integrated, the storage stack behaved abnormally and remained in a pending state internally)
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Write、Read、Erase、Invalid 接口都是异步完成的，除了按照 7.1 在关键函数打断点外，还需确认:

The Write, Read, Erase, and Invalid interfaces are all completed asynchronously. In addition to setting breakpoints at key functions according to 7.1, it is also necessary to confirm:


1.在 NvMPollingMode 未勾选的情况下，Fee/Ea 是否调用了 NvM_JobEndNotification、NvM_JobErrorNotification，如果未调用，需确认 Fee/Ea 是否配置了 Fee/EaNvmJobEndNotification、Fee/EaNvmJobErrorNotification 并在运行过程中调用。

1.When NvMPollingMode is not checked, whether Fee/Ea calls NvM_JobEndNotification and NvM_JobErrorNotification; if not called, confirm whether Fee/Ea is configured with Fee/EaNvmJobEndNotification and Fee/EaNvmJobErrorNotification and calls them during operation.

2.在 Fee/EaPollingMode 未勾选的情况下，Fls/Eep_62 是否调用了 Fee/Ea_JobEndNotification，如果未调用，需确认 Fls/Eep_62 是否配置了 Fls/EepJobEndNotification、Fls/EepJobErrorNotification 并在运行过程中调用。

2.When Fee/EaPollingMode is not checked, whether Fls/Eep_62 calls Fee/Ea_JobEndNotification; if not called, confirm whether Fls/Eep_62 is configured with Fls/EepJobEndNotification and Fls/EepJobErrorNotification and calls them during operation.


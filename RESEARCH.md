[← AmberHan](https://github.com/AmberHan)

# 杨冬晗 · 研究与经历

我在扬州大学信息工程学院学习物联网工程，本科时做过传感器采集、无线通信和车载预警。研究生阶段转向计算机科学与技术，主要研究可逆逻辑与量子线路优化。

## 量子线路综合与优化

[基于可逆逻辑的量子线路的综合与优化](https://kns.cnki.net/kcms2/article/abstract?v=2R7H8JGA7Ex3dYDEj6VVrKCjR6ypu2hoBy_aw-qbFiwEPNhgX48hCbakWnhoTEIG0aZPZmIRF0vESLd8ingaHXbDW3M4vyAJ7rl45p2v1VygpDGUq4nDqHFSEfpc9ozY3Epaduecufnn9HFSbvYmOQ==&uniplatform=NZKPT&language=CHS)　·　毕业设计，2020.03 – 2022.06

- [Oracle 线路优化](https://github.com/AmberHan/OracleOptimise)　用最小权匹配和模板匹配简化线路，仓库里附有随机数据集及优化后的 TFC 文件。
- [ESOP 线路优化](https://github.com/AmberHan/EsopOptimise)　先提取可共享的部分，再应用六组匹配模板。仓库保留了基准线路和实验结果。
- [Grover 与 0–1 背包](https://github.com/AmberHan/Grover_Bag)　构造 V 门，实现专用和通用两种加法器线路。
- [电路搜索](https://github.com/AmberHan/Circuit_BFS)　通过广度优先搜索，寻找能实现给定矩阵的电路。

## 工程实践

### 驾驶员疲劳检测　·　2018 – 2021

在[车载预警系统](https://github.com/AmberHan/GPRS_GPS_Heart_TGAM_Camera)中，我负责接收车载设备数据、判断疲劳状态并实时预警。随后参与[基于决策树的疲劳分级](https://github.com/AmberHan/driver)，负责数据存储和分类。

### 远程实验平台　·　2019 – 2020

我负责打通浏览器、服务器和学校实验箱之间的双向通信。学生提交的程序经服务器下发到实验室电脑，编译后烧录到设备。传感器数据通过 ZigBee 和 MQTT 返回，学生可以在网页上查看。[查看通信流程与代码](https://github.com/AmberHan/virtual-simulation-experiment)

### 物流管理系统　·　2019 – 2021

参与订单审批、报表统计和权限管理功能开发，主要负责前端页面与 SQL 存储过程，使用 EasyUI 和 C#。

### 嵌入式系统　·　2017 – 2018

- [棉纺防火监测](https://github.com/AmberHan/STM32F4_Send)　用 STM32 采集温湿度、三相电压和电流，通过无线模块汇总数据并上传云端。[查看数据展示页面源码](https://github.com/AmberHan/STM32F4_Website)
- [烟雾与红外监测](https://github.com/AmberHan/curriculum-design)　负责底层数据传输与 GPRS 短信报警。
- [网络考试模拟系统](https://github.com/AmberHan/DES_RES)　课程设计，比较对称加密与非对称加密的实现。

## 论文

- [《基于STM32的棉纺防火现场数据的采集和传输的研究》](https://kns.cnki.net/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFDLAST2019&filename=GWDZ201905010&v=G4lKY6Y2VmPrp89X%25mmd2FMQ6F6pusHyr5uRrM%25mmd2FQHl1iQhT6tANswzXPWde5rFsaIuUPu)，第一著作人
- [《基于云平台的棉纺防火安全服务系统设计》](https://kns.cnki.net/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFDLAST2019&filename=JSYW201901051&v=BOsuNl824pYEG6W94F3mqWEH9NyA1cOsBRumnzZ7kiIfBzwFuvjPg1%25mmd2FgGXBIOJEH)
- [《基于Cirq的Deutsch-Jozsa电路综合算法》](https://kns.cnki.net/kcms2/article/abstract?v=2R7H8JGA7EwvqcbZPnsGYk-XFtJGRbHMzMmZZ4Wg8SZ_x9XIgXbgmuSbv20DQ4wqo7RTcxPr5HFYQGFj3Llo19t3QAGoxvmdj8UKJ_4d8XA-9DhEKvDpfDbPPx0XvUWHcHW7CXnagzyrqeue79qV7g==&uniplatform=NZKPT&language=CHS)
- [《基于最小权和模板匹配的Oracle线路优化》](https://kns.cnki.net/kcms2/article/abstract?v=2R7H8JGA7EwvqcbZPnsGYk-XFtJGRbHMzMmZZ4Wg8SZ_x9XIgXbgmheuHRmUWjHumf6ebpYipd9Fd5Q8i3C0Ke6nzk4f0SlID8DQ__1IGpZVEUN2FVS9at7nioWdo0OK5lfTOLmAXQcQqdTi7xuIjA==&uniplatform=NZKPT&language=CHS)

## 专利与软件著作权

- 《一种基于决策树的驾驶员疲劳等级分类方法》　发明 · `202111213233.6`
- 《一种基于生理参数的驾驶员疲劳检测方法》　发明 · `201910215255.2`
- 《棉纺防火安全服务系统》　实用新型 · `201821061365.5`

<details>
<summary>软件著作权登记记录（5 项）</summary>

- 《基于ZigBee的土壤信息采集系统》　第一著作人　`2020SR0758126`
- 《网络考试模拟系统》　第一著作人　`2020SR0736212`
- 《基于STM32的棉纺防火监控系统》　第一著作人　`2018SR759785`
- 《智能安防系统》　第一著作人　`2018SR757018`
- 《棉纺防火数据存储与管理系统软件》　`2018SR254766`

</details>

## 在校经历

- **扬州大学信息工程学院**　计算机科学与技术研究生，2019 年推免入学。本科就读于物联网专业，2015 – 2019 年。
- **奖学金与荣誉**　校长一等奖学金（2016、2019、2020），国家励志奖学金（2018），扬州大学优秀毕业生（2019）。
- **校园与志愿服务**　曾任班长、院学生会学习部部长和青年志愿者协会副会长，参与扬州市图书馆和鉴真寺志愿服务。

# Material Chemical Engineering SIG
## 概述
Material Chemical Engineering SIG是 CANN 面向工业制造的领域算子仓：以材料、化学与过程工业为起点，服务工业制造中研发（设计、仿真、试制）与生产（控制、质量、运行优化）两类负载，把工业模型里“框架不支持或需要多次 kernel launch”的子图，下沉为可独立编译、可参考验证、可 benchmark 的 Ascend C 算子，是现有算子SIG组在行业垂直领域的扩展和补充。

## 核心定位
工业制造模型的 NPU 融合算子底座。
上游：材料与分子模拟、PDE / 结构仿真、图与几何表征、过程控制、生产时序等工业模型
下游： CANN 上的单 kernel 替换。

## 工作目标（Goals）
实现三大核心目标：
1. 定制化适配分子模拟、工艺预测等场景，解决通用算子行业适配性不足问题；
2. 通过性能优化与多框架兼容，降低行业用户使用门槛；
3. 开源共建模式推动技术共享，加速化工 AI 研发效率。

## 工作愿景（Vision）
为化工行业提供开箱即用的AI工具链，同时能够为钢铁、重工、冶炼等连续过程工业建立可复制的领域算子建设范式。

## 成员
### Maintainer列表
- 黄剑兴 [@Huang-jianxing](https://gitcode.com/Huang-jianxing), huangjianxing4@huawei.com
- 张玉橙 [@Splendid2025](https://gitcode.com/Splendid2025), zhangyucheng23@huawei.com
- 周吉彬 [@gcw_Vy5QKdan](https://gitcode.com/gcw_Vy5QKdan), zhoujibin@dicp.ac.cn
- 高菲 [@gaofei06](https://gitcode.com/gaofei06), gaofei06@petrochina.com.cn
- 祝晓庆 [@xiaoqingzhu](https://gitcode.com/xiaoqingzhu), qingxiaopig@163.com
### Committer列表
- 滕雯娟 [@weixin_70309958](https://gitcode.com/weixin_70309958), 920501429@qq.com
- 高梓博 [@gaozibo](https://gitcode.com/gaozibo), gaozibo@petrochina.com.cn
- 夏晨阳 [@xiachenyang](https://gitcode.com/xiachenyang), xiachenyang@honeycombtech.com
- 田玉峰 [@gcw_aFElX4nd](https://gitcode.com/gcw_aFElX4nd), tianyufeng@honeycombtech.com
- 刘非 [@magiclf0716](https://gitcode.com/magiclf0716), liuf23357@gmail.com
- 刘海东 [@haikuo](https://gitcode.com/haikuo), aliutec@163.com
- 马博文 [@TokenDance](https://gitcode.com/TokenDance), iambowen.m@qq.com
- 郭光浩 [@guoguanghao](https://gitcode.com/guoguanghao), guoguanghao@huawei.com
- 关文婷 [@guanwenting](https://gitcode.com/guanwenting), guanwenting@huawei.com
- 郑柳琪 [@imSixSeven](https://gitcode.com/imSixSeven), 2557692481@qq.com
- 张强豪 [@zhangqianghao](https://gitcode.com/zhangqianghao), 1964035193@qq.com
- 李姝漫 [@LiizzMM](https://gitcode.com/LiizzMM), 1404537011@qq.com
## 社区运作
### 会议组织
- 公开的会议时间：北京时间，两周一次例会，单周(每月第一、第三周，节假日)跳过，周五下午14:00-14:30
- [议题申报](https://etherpad-cann.meeting.osinfra.cn/p/sig-Material-Chemical-Engineering)
- [会议地址](https://meeting.osinfra.cn/cann)
### 会议纪要
- [会议纪要](https://etherpad-cann.meeting.osinfra.cn/p/sig-Material-Chemical-Engineering)
## SIG订阅
- [邮件订阅](https://mailweb.cann.osinfra.cn/mailman3/lists/mce.cann.osinfra.cn/)
## 仓库清单
- [仓库地址](https://gitcode.com/cann/mat-chem-sim-pred)


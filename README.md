# 松间棋

Windows x64 离线围棋练习客户端，支持 19 路棋盘、死活与手筋训练、定式、名局、SGF 复盘及本机 KataGo 对弈。

[下载最新版本](https://github.com/jwine1/Go/releases/latest)

- 首次使用推荐下载名称含 Setup 的 EXE。双击安装，在桌面打开「松间棋」。
- 名称含 Portable 的 EXE 可直接打开。两种版本都无需安装 Node.js 或另行下载模型。
- F11 切换全屏，右上角设置可导出及恢复本地进度。安装版启动时联网检查更新，下载和重启由用户确认。免安装版从下载页面获取新版。
- 当前 Windows 文件未经代码签名。请核对发布地址和 SHA256SUMS.txt。学习记录保存在本机。请勿在公开问题中提交私人棋谱或备份。

## 学习资料

仅供免费非商业学习。段级位按原始题集难度、主线长度分组，仅用于训练筛选。古谱提供参考着手，未覆盖的变化不判错。

- [Go Game Guru](https://github.com/gogameguru/go-problems) 的 Weekly Go Problems 由 An Younggil 与 David Ormerod 编写。调整了局面和着手的数据格式，选取主线及部分标记的正解，添加中文提示与参考级位。该部分改编数据按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 共享。
- [UliGo 古典练习](https://www.u-go.net/classic/) 中的《棋经众妙》《玄玄棋经》《官子谱》局面与参考着手，感谢 Ulrich Goertz、Jean-Pierre Vesinet 与 Flygo。
- [Kogo's Joseki Dictionary](https://waterfire.us/joseki.htm) © 1998–2014 Gary Odom，贡献者 Alexandre Dinerchtein、Andre Ay、Stefan Verstraeten。客户端展示经规则检查的着手树，包括旧定式及误着。
- 秀策和道策历史棋局的落子记录参考 [Andries Brouwer / CWI](https://homepages.cwi.nl/~aeb/go/games/)，去除现代评注并重建主线。
- [KataGo](https://github.com/lightvector/KataGo/releases/tag/v1.15.3) 使用 Eigen CPU 后端和 [g170 小型网络](https://katagotraining.org/network_license/)。估算胜率与推荐着手仅供参考。

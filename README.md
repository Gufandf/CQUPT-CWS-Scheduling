<p align="center">
  <img src="templates/icon.svg" width="72" height="72" alt="重邮学生排班系统图标" />
</p>

<h1 align="center">重邮学生排班系统</h1>

<p align="center">
  重庆邮电大学勤工助学中心学生打印社排班工具<br/>
  输入学号 → 自动获取课表与考试 → 生成单双周值班表 → 导出 Excel
</p>

## 界面预览

| 日间模式 | 深夜模式 |
| --- | --- |
| ![日间模式](docs/screenshots/main-light.png) | ![深夜模式](docs/screenshots/main-dark.png) |

| 课表与考试弹窗 | 值班模板编辑器 |
| --- | --- |
| ![课表预览弹窗](docs/screenshots/course-modal.png) | ![值班模板编辑器](docs/screenshots/template-editor.png) |

## 快速开始

1. 安装依赖：`pip install requests urllib3`
2. 启动服务：Windows 双击 `start.bat`，其他平台运行 `python3 app.py`
3. 浏览器打开 `http://localhost:8765`
4. 点击顶部 **文件 → 导入学号…** 输入学号（每行一个），点击左下角 **开始排班**

## 功能

- **课表与考试获取**：根据 10 位学号自动抓取当前学期课表和考试安排，冲突时段不排班。
- **自动排班**：自动均衡每人班次数；可在「编辑」菜单开启**限制每人每周班次**或**连续排班**。
- **拖拽与锁定**：支持拖拽调班；支持锁定单个班次位置或锁定整位同学。
- **课表管理**：点击学生姓名查看课表与考试，可点击忽略单门课程/考试，或按周批量忽略。
- **自定义模板**：在「编辑 → 编辑值班模板」中自定义排班日分组、班次时间、人数、单双周与冲突节次。
- **多视图与导出**：支持值班表 / 空课表与单双周切换；支持导出 Excel（值班表附带人员表）及 JSON 数据/模板。
- **搜索与主题**：支持按姓名/学号搜索列表，支持日间、深夜与跟随系统主题。

## 注意事项

1. **网络环境**：抓取课表与考试需要连接校园网或 VPN，且须通过 `app.py` 启动访问。
2. **数据保存**：页面刷新后数据会重置，请通过 **文件 → 导出数据** 保存 JSON，下次使用 **导入数据** 恢复。
3. **离线导出**：导出 Excel 依赖在线加载的 SheetJS 库，完全离线环境下无法导出。

## 致谢

课表接口参考自 [CQUPT-ics](https://github.com/caoqianhe/CQUPT-ics) 与 [cqupt-sdk](https://github.com/juzi214032/cqupt-sdk)。

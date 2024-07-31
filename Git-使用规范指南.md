# Git 使用规范指南

## 分支命名规则

### 单人维护
如果项目由一个人维护，分支名可以不用带用户名层级。  
示例：`feature-add-chainwork`

### 多人维护
如果项目由多人维护，每个人切出来的分支应放在自己的用户名下面。  
示例：  
`robin/feature-add-chainwork`  
`frank/fix-bug`

### 分支命名
分支名需要带有一定的含义，并与GitHub上的issue号相关联（如果有）。  
示例：`feature-add-chainwork-3`

## 提交信息规范
根据提交的功能类型，选择对应的前缀标识，并在最后带有 #issue号（如果有，GitHub会自动做关联）
- `feat`：增加新功能。
- `fix`：修复问题/BUG。
- `style`：代码风格相关无影响运行结果的更改。
- `perf`：优化/性能提升。
- `refactor`：重构。
- `revert`：撤销修改。
- `test`：测试相关。
- `docs`：文档/注释。
- `chore`：依赖更新/脚手架配置修改等。
- `workflow`：工作流改进。
- `ci`：持续集成。
- `types`：类型定义文件更改。
- `wip`：开发中。

示例：`feat: add-chainwork #3` （注意:和#的前后空格）  
所有提交日志必须全用英文注释。

## Pull Request 管理

### 分支环境
- `dev`：作为开源环境分支，可用于随意覆盖测试。
- `test`：所有合并到 `test` 分支的操作需要通过提交 Pull Request 进行，并选择 `squash` 合并。
- `main`：在 `test` 测试没有问题后，可以发布的版本合并到 `main` 分支。

### 合并策略
- 确保在合并到 `main` 分支前，在 `test` 分支进行充分的测试和验证。
- `test` 分支合并到 `main` 分支，需要提交 Pull Request，只需要同步，**不要**选择 `squash` 合并

请团队成员遵守以上规范，以促进项目的健康发展和维护。

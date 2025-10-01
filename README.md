# semi-admin-monorepo

基于semi design vue、nestjs写的一套全栈框架

#pnpm monorepo

- 生成配置文件

```bash
touch pnpm-workspace.yaml
```

- 在工程根目录下初始化 该命令会往上找直到找到pnpm-workspace.yaml

```bash
pnpm --workspace-root [...] (init、)
```

或

```bash
pnpm -w [...] (init、)
```

或

```bash
pnpm -C 子包路径 [...] (init、)
```

- 子包一般使用命名空间 @XXXX

- 由于在node环境里面所以给他type加上module
- Node 有两套模块系统（CJS和ESM）

# 环境版本锁定问题

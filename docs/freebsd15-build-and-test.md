# FreeBSD 15.1 构建与运行记录

- 日期：2026-12-10
- 测试机：FreeBSD 15.1-RELEASE amd64（VM111，4 vCPU / 8 GiB）
- 工具链：nasm 2.16.03
- 分支：`freebsd`（基于 `master`）

## 结论

NASM 16 位源码 **21/23 汇编通过**；2 个在新版 NASM 下报“未指定操作数大小”。

## 记录

```text
codeOfAssembly OK=21 FAIL=2
FAIL booktool/c14/c14_core.asm: operation size not specified
FAIL booktool/c15/c15_core.asm: operation size not specified
```

命令：

```sh
find booktool -name '*.asm' | while IFS= read -r f; do
  (cd "$(dirname "$f")" && nasm -f bin "$(basename "$f")" -o /tmp/out.bin)
done
```

## 原因

- 上游 CI 固定使用 NASM 2.07（书中原始工具链）；本机是 NASM 2.16.03，对省略操作数大小的写法更严格。
- 这些是实模式引导/内核片段，未在 QEMU 中逐章运行。
Welcome to the amice wiki!

# Runtime environment variables

## 字符串加密

| 变量名                            | 说明                                                                                                                             | 默认值   |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------|-------|
| AMICE_STRING_ENCRYPTION | 是否启用字符串加密：<br/>• `true` —— 启用；<br/>• `false` —— 关闭; | true |
| AMICE_STRING_ALGORITHM         | 控制字符串的加密算法：<br/>• `xor` —— 使用异或加密字符串。<br/>• `simd_xor` —— (beta) 使用SIMD指令的异或加密字符串。                                             | aes   |
| AMICE_STRING_DECRYPT_TIMING    | 控制字符串的解密时机：<br/>• `global` —— 程序启动时在全局初始化阶段一次性解密所有受保护字符串；<br/>• `lazy` —— 在每个字符串首次被使用前按需解密（随后可缓存）。 <br/>  备注：解密在栈上的字符串不支持这个配置！ | lazy  |
| AMICE_STRING_STACK_ALLOC       | (beta) 控制解密字符串的内存分配方式：<br/>• `true` —— 将解密的字符串分配到栈上；<br/>• `false` —— 将解密的字符串分配到堆上。<br/>  备注：栈分配模式下仅支持 `lazy` 解密时机！            | false |
| AMICE_STRING_INLINE_DECRYPT_FN | 控制是否内联解密函数：<br/>• `true` ——内联解密函数；<br/>• `false` —— 不内联解密函数。                                                                   | false |

## 间接指令

| 变量名                            | 说明                                                                                                                             | 默认值   |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------|-------|
| AMICE_INDIRECT_BRANCH | 是否启用间接指令：<br/>• `true` —— 启用；<br/>• `false` —— 关闭; | true |
| AMICE_INDIRECT_BRANCH_FLAGS | 间接指令的额外混淆扩展功能，以逗号分隔的字符串形式指定。可选扩展包括：<br/>• `insert_dummy_block` —— 在无条件跳转（`br label`）转换为`indirectbr`时，插入一个或多个虚假的基本块（dummy block），执行 1~3 条无意义的计算指令（如空加法、位运算等），再跳转至真实目标块；<br/>• `chained_dummy_blocks` —— 增强 `insert_dummy_block`，支持插入多个连续的虚假块，形成跳转链，显著增加控制流复杂度；| `""`（空字符串，表示无额外扩展） |




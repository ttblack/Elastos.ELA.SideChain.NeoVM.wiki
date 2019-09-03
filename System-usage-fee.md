# 系统使用费

## 系统调用手续费

| SysCall                         | ELA   |
| ------------------------------- | ----- |
| Runtime.CheckWitness            | 0.02   |
| Blockchain.GetHeader            | 0.01   |
| Blockchain.GetBlock             | 0.02   |
| Blockchain.GetTransaction       | 0.01   |
| Blockchain.GetTransactionHeight | 0.01   |
| Blockchain.GetAccount           | 0.01   |
| Blockchain.CreateAsset          | 500  |
| Blockchain.GetAsset             | 0.01   |
| Contract.Create                 | 50   |
| Blockchain.GetContract          | 0.01   |
| Transaction.GetReferences       | 0.02   |
| Asset.Create                    | 500  |
| Asset.Renew                     | 500  |
| Storage.Get                     | 0.01   |
| Storage.Put [per KB]            | 0.1     |
| Storage.Delete                  | 0.01   |
| 其它（每行OpCode）              | 0.0001 |

## 指令费用

| Instrucation                     | ELA   |
| -------------------------------- | ----- |
| OpCode.PUSH16 [or less]          | 0     |
| OpCode.NOP                       | 0     |
| OpCode.APPCALL                   | 0.001  |
| OpCode.TAILCALL                  | 0.001  |
| OpCode.SHA1                      | 0.001  |
| OpCode.SHA256                    | 0.001  |
| OpCode.HASH160                   | 0.002  |
| OpCode.HASH256                   | 0.002  |
| OpCode.CHECKSIG                  | 0.01   |
| OpCode.CHECKMULTISIG（每个签名） | 0.01   |
| 其它（每行OpCode）               | 0.0001 |


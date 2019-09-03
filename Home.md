### 介绍

  NeoVM侧链是亦来云项目的一条侧链项目，主要基于亦来云 "Elastos.ELA.SideChain" 为基础开发，本侧链项目除了基本的跨链转账功能外，主要是集成了Neo项目的智能合约虚拟机----NeoVM,所以本侧链的项目名为:Elastos.ELA.SideChain.NeoVM。

### 兼容性

由于亦来云项目和Neo2.0项目都是基于区块链的UTXO模型设计，所以关于链上交易和区块的结构非常类似，所以对基于Neo2.0项目上的合约项目可以达到99%的兼容性。目前从技术角度看，剩下的1%就是共识算法的不同和因为NeoVM的版本的不同。

###  开发工具

本着减少合约开发人员学习的成本目的，通过我们自己内部测试，已经完全兼容Neo的开发工具生成的合约代码。因为NeoVM是基于avm字节码运行，所以也完全兼容python,java,C#等语言编写的Neo合约代码。

### 参数和返回值

在布署和调用一个合约的时候,或者调用一个合约方法的时候，有时候需要指定一些参数。在NeoVM中参数类型是byte类型的。在源码中定义如下：

```go
type ContractParameterType byte

const (
	Signature ContractParameterType = iota
	Boolean
	Integer
	Hash160
	Hash256
	ByteArray
	PublicKey
	String
	Object
	Hash168
	Array = 0x10
	Void  = 0xff
)
```
这些也是和Neo项目完全一致的。

###  合约测试RPC接口

在NeoVM侧链中实现了一个RPC方法（invokeScript）进行简单测试。调用方法和参数格式完全和Neo项目的invokeScript方法一样。
除了这个方法外，我们还提供了其他两个RPC接口，可以测试已经布署过的合约和查看一些操作指令的gas消耗.
[(点击前往)](https://github.com/ttblack/Elastos.ELA.SideChain.NeoVM/wiki/RPC-Interface)

### 系统使用费

NeoVM侧链的系统费用分为交易手续费(fee)和合约使用费(gas)。

因为合约的布署和调用都是通过交易完成的，所以交易手续费是一定要支付的。gas是执行合约所需费用，和Neo项目一样，单次执行费用在10gas以下的智能合约是不需要支付gas的。如果单次调用费用超过10gas,则系统会减去10gas的免费额度。

NeoVM侧链的gas费用不同于Neo项目的地方在于我们在Neo收费的基础上减少了10倍。具体额度也可以[点击这里](https://github.com/ttblack/Elastos.ELA.SideChain.NeoVM/wiki/System-usage-fee)前往查看。

### 提供合约的系统API

在编写合约的时候，会遇到一些访问链上数据或一些工具算法，这些功能也在虚拟机内做了处理。为了方便大家，我们做了统计，[点击这里](https://github.com/ttblack/Elastos.ELA.SideChain.NeoVM/wiki/Contract-API)前往查看.

### 关于代币合约

Neo的智能合约的代币合约标准称为Nep5。在Neo生态中代币合约是应用最多的一个合约，所以我们提供了[合约标准和示例代码](https://github.com/ttblack/Elastos.ELA.SideChain.NeoVM/wiki/Nep5-standard)。



合约的布署和调用是通过发送一个特殊交易进行布署。需要使用[Elastos.ELA.Client.SideChain](https://github.com/elastos/Elastos.ELA.Client.SideChain/tree/NeoVM) 客户端通过发送deploy交易进行布署和调用。需要注意的是要使用**NeoVM**分支。
### 合约布署
> ./side-cli wallet -t create -d --avm Nep5.avm --fee 0.001 --gas 490.001 --params='["String","Array"]' --returntype=Object

 -d:表示deploy 布署合约
 
--avm:需要布署的合约代码文件路径

--params: 合约的参数类型

--returntype:合约的返回类型

--gas:布署合约的gas费用，布署需要500个gas,但有10个免费额度，合约的返回指令(ret)需要消耗0.001个gas，所以需要指定490.001.

### 合约调用
>./side-cli wallet -t create -i --hex 1c483e6d46c2fd9678392bc225d0e2ab93223eea25 --fee 0.001 --from EeuTU5nY5RtyKbYSPHmT7934aexapBeECT --to CfHhqtVCo7RBzg4427kzryqxCk1uRyjZbZ --amount 1 -p 123 --params='[{"String":"deploy"},{"Array":[{"Hash160":"21ee9737eda27983b2c72259dc4d81635fb9da09c8"},{"Hash160":"1cfa5dc776704d23dbeae42ba8e97c77efaee4180d"},{"Integer":1}]}]' --gas 0

-i:表示invoke 调用合约

--hex:要调用的合约hash

--params:调用合约的具体参数值,具体可以看(参数和返回值)

--gas:需要指定的gas消耗



## 介绍：
Nep5是Neo的第五号改进协议，目的是实现一套统一的合约交互方法，以便于系统对一套基于Token发行的合约采用相同协议进行维护。

下面我们就对Neo规定的这一套标准方法和参数进行介绍：

## 方法
### totalSupply 

>public static BigInteger totalSupply()

返回Token发行总量

### name

>public static string name()

返回Token的名字，例：myToken。

该方法必须每次调用时，都返回相同的名字，有且只有一个名字。

### symbol

>public static string symbol()

返回Token的计量单位的一个简单描述。建议3-8字符，不能使用空白字符和换行符，只能使用26个英文字母。

该方法必须每次调用时，都返回相同的字符。

### decimals

>public static byte decimals()

返回Token使用的小数的位数，即数值精度。

例如：如果返回8,则表示Token的最小精度为Token数量除以100,000,000后得到的最小数额。

该方法必须每次调用时，都返回相同的数值。

### balanceOf

>public static BigInteger balanceOf(byte[] account)

返回account的帐户余额。

为了账户安全性，要对参数account进行长度判断,ELA的地址hash为21个字节。如果不对，则需要throw一个异常。另外，如果是一个没有使用的地址hash，则需要返回0 。

### transfer

>public static bool transfer(byte[] from, byte[] to, BigInteger amount)

转账接口。从账户from转到to账户，转账金额为amount。

参数from和to为合法的地址哈希，长度为21个字节，如果不对，则需要throw一个异常。

参数amount应该大于等0,如果小于0,则需要throw一个异常。

函数需要调用系统指令“Neo.Runtime.CheckWitness”对from进行调用者权限判断。如果此函数调用者为from,则处理转账。否则返回false。

如果from为函数调用者并且账户中金额大于等于amount,则此函数处理转账,并返回true。否则返回false.

如果amount为0,此函数应该返回true。

如果此函数返回true,则应该广播一个transfer事件。用于通知外面产生了一个转账事件。

### Event事件
### transfer
``` C#
[DisplayName("transfer")]
public static event Action<byte[], byte[], BigInteger> Transferred;
```
此事件需要在三种情况下触发。

1.发行token。此时,from地址哈希为null。

2.销毁token。此时，to地址哈希为null。

3.触发transfer转账接口函数的时候，如果转账成功则需要广播的事件。



----------------
下面我们提供一个完整的demo，以方便理解:

```C#

using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;
using System;
using System.Numerics;

namespace Nep5Test
{
    public class Contract1 : SmartContract
    {
        [System.ComponentModel.DisplayName("transfer")]
        public static event Action<byte[], byte[], BigInteger> Transfered;
       // public static event deleTransfer Transfered;
        public delegate void deleTransfer(byte[] from, byte[] to, BigInteger value);

        private const ulong decimals = 100000000;
        private const string name = "zcoin";
        private const string symbol = "z";
        public static readonly byte[] superAdmin = Neo.SmartContract.Framework.Helper.ToScriptHash("EeVY3DD2rD199vdFHLtQpWwDJNMDDF35VF");
        public static Object Main(string method, object[] args)
        {
           if(Runtime.Trigger == TriggerType.Application)
           {
                if (method == "deploy")
                {
                    //发行资产
                    return Deploy();
                }
                else if (method == "name")
                {
                    return Name();
                }
                else if (method == "symbol")
                {
                    return Symbol();
                }
                else if (method == "totalSupply")
                {
                    return TotalSupply();
                }
                else if (method == "transfer")
                {
                    return Transfer((byte[])args[0], (byte[])args[1], (BigInteger)args[2]);
                }
                else if (method == "balanceOf")
                {
                    return BalanceOf((byte[])args[0]);
                }
                else if(method == "decimals")
                {
                    return Decimals();
                }
                return "true";
           }
            return "not application contract";
        }
       
        public static bool Deploy()
        {
            if (!Runtime.CheckWitness(superAdmin))
            {
                return false;
            }
            StorageMap asset = Storage.CurrentContext.CreateMap("asset");
			BigInteger totalSupply = asset.Get("totalSupply").AsBigInteger();
			if(!totalSupply.Equals(0))
			{
                return false;
			}
            totalSupply = 3000000;
            BigInteger totalDeploy = totalSupply * decimals;
            asset.Put("totalSupply", totalDeploy);
            asset.Put(superAdmin, totalSupply);
            Transfered(null, superAdmin, totalDeploy);
            return true;
        }

        public static String Name()
        {
            return name;
        }

        public static BigInteger TotalSupply()
        {
            StorageMap asset = Storage.CurrentContext.CreateMap("asset");
            return asset.Get("totalSupply").AsBigInteger();
        }

        public static String Symbol()
        {
            return symbol;
        }

        public static BigInteger BalanceOf(byte[] account)
        {
            if (!account.Length.Equals(20))
            {
                throw new InvalidOperationException("the parameter account should be 21-bytes address");
            }
         
            StorageMap asset = Storage.CurrentContext.CreateMap("asset");
            return asset.Get(account).AsBigInteger();
        }

        public static BigInteger Decimals()
        {
            return 8;
        }

        public static bool Transfer(byte[] from, byte[] to , BigInteger value)
        {
            if (!from.Length.Equals(20))
            {
                throw new InvalidOperationException("the parameter from and to should be 21-bytes address");
            }
            if (value < 0)
            {
                throw new InvalidOperationException("the parameter amount must bigger than 0");
            }
            if (!Runtime.CheckWitness(from))
            {
                return false;
            }
            StorageMap asset = Storage.CurrentContext.CreateMap("asset");
            BigInteger fromValue = asset.Get(from).AsBigInteger();
            if (fromValue < value)
            {
                return false;
            }
            asset.Put(from, fromValue - value);
            BigInteger toValue = asset.Get(to).AsBigInteger();
            asset.Put(to, toValue + value);
            Transfered(from, to, value);
            return true;
        }
        
    }
}

```
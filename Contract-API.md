# 一。Account 类
  	public byte[] ScriptHash();
  	public long GetBalance(byte[] asset_id);
  	public static extern bool IsStandard(byte[] scripthash);
  	
  	
# 二。Asset 类
  	public static Asset Create(byte asset_type, string name, long amount, byte precision, byte[] owner, byte[] admin, byte[] issuer);
  	public uint Renew(byte years);
  	public byte[] AssetId;
  	public byte AssetType;
  	public long Amount;
  	public long Available;
	public byte Precision;
	public byte[] Owner;
	public byte[] Admin;
	public byte[] Issuer;
	
# 三。Header类

	public byte[] Hash；
    public uint Version;
    public byte[] PrevHash;
    public byte[] MerkleRoot;
    public uint Timestamp;
    public uint Index;
    public ulong ConsensusData;
    
# 四。Block类
	  public Transaction GetTransaction(int index);
	  public int GetTransactionCount();
	  public Transaction[] GetTransactions();
	  
# 五。Blockchain类
    public static Account GetAccount(byte[] script_hash);
    public static Asset GetAsset(byte[] asset_id);
    public static Block GetBlock(uint height);
    public static Block GetBlock(byte[] hash);
    public static Contract GetContract(byte[] script_hash);
    public static Header GetHeader(uint height);
    public static Header GetHeader(byte[] hash);
   	public static uint GetHeight();
    public static Transaction GetTransaction(byte[] hash);
    
# 六。Contract类
    public byte[] Script;
    public StorageContext StorageContext;
    public static Contract Create(byte[] script, byte[] parameter_list, byte return_type, bool need_storage, string name, string version, string 					author, string email, string description);
    public static Contract Migrate(byte[] script, byte[] parameter_list, byte return_type, bool need_storage, string name, string version, string 					author, string email, string description);
    public static extern void Destroy();
    
# 七。InvocationTransaction类
   	public byte[] Script;
   	
# 八。Transaction类
   	public byte[] Hash;
  	public byte Type;
   	public TransactionAttribute[] GetAttributes();
   	public TransactionInput[] GetInputs();
   	public TransactionOutput[] GetOutputs();
   	public TransactionOutput[] GetReferences();
   	public TransactionOutput[] GetUnspentCoins();
   	
# 九。Iterator类
   	public bool Next();
   	public TKey Key;
   	public TValue Value;
   	
# 十。Runtime类
   	public static TriggerType Trigger;
   	public static uint Time;
   	public static bool CheckWitness(byte[] hashOrPubkey);
   	public static void Log(string message);
   	public static void Notify(params object[] state);
   	
# 十一。Storage类
    public static StorageContext CurrentContext；
    public static void Delete(StorageContext context, byte[] key);
    public static void Delete(StorageContext context, string key);
    public static Iterator<byte[], byte[]> Find(StorageContext context, byte[] prefix);
    public static Iterator<string, byte[]> Find(StorageContext context, string prefix);
    public static byte[] Get(StorageContext context, byte[] key);
   	public static byte[] Get(StorageContext context, string key);
   	public static void Put(StorageContext context, byte[] key, byte[] value);
   	public static void Put(StorageContext context, byte[] key, BigInteger value);
   	public static void Put(StorageContext context, byte[] key, string value);
   	public static void Put(StorageContext context, string key, byte[] value);
   	public static void Put(StorageContext context, string key, BigInteger value);
   	public static void Put(StorageContext context, string key, string value);
   	
# 十二。TransactionAttribute类
    public byte Usage;
    public byte[] Data;
    
# 十三。TransactionInput类
    public byte[] PrevHash;
    public ushort PrevIndex;
    
# 十四。TransactionOutput类

 	public byte[] AssetId;
    public long Value;
    public byte[] ScriptHash;

# 十五。ExecutionEngine类
    public static IScriptContainer ScriptContainer;
    public static byte[] ExecutingScriptHash；
   	public static byte[] CallingScriptHash;
    public static byte[] EntryScriptHash；

# 十六。Helper类
    public static BigInteger AsBigInteger(this byte[] source);
    public static byte[] AsByteArray(this BigInteger source);
    public static byte[] AsByteArray(this string source);
    public static string AsString(this byte[] source);
    public static byte[] Concat(this byte[] first, byte[] second);
    public static object Deserialize(this byte[] source);
    public static byte[] HexToBytes(this string hex);
    public static byte[] Range(this byte[] source, int index, int count);
    public static byte[] Serialize(this object source);
    public static byte[] Take(this byte[] source, int count);
    public static Delegate ToDelegate(this byte[] source);
    public static byte[] ToScriptHash(this string address);
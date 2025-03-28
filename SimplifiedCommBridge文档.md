
# 通讯协议初始化指南
** 安装SimplifiedCommBridge Nuget包
## Modbus TCP 协议配置
```csharp
// 创建通讯服务实例
var commService = new CommunicationService();

// 初始化协议字典
commService.Protocols = new Dictionary<string, ICommunicationProtocol>();

// 添加Modbus TCP协议
commService.Protocols.Add("ModbusTCP", new ModbusTcpProtocol());

// 配置协议参数
commService.ConfigureProtocol("ModbusTCP", new Dictionary<string, object>
{
    {"IP", "127.0.0.1" },  // 设备IP地址
    {"Port", 502 }         // Modbus端口
});
```
### ModbusTCP协议构造函数
```csharp
//在构造modbus协议时可以传入地址转换方法，比如将plc地址X0转换为对应的modbusTCP地址，这样在定义
变量的时候会方便很多
commService.Protocols = new Dictionary<string, ICommunicationProtocol>(GetModbusAddress);
//汇川H5U plc地址转换为modbus地址示例
Dictionary<string, ushort> ModbusAddDic = new Dictionary<string, ushort>()
{
                { "M", 0X0000 },
                { "B", 0X3000 },
                { "S", 0XE000 },
                { "X", 0XF800 },
                { "Y", 0XFC00 },
                { "D", 0X0000 },
                { "R", 0X3000 }
};
ushort GetModbusAddress(string AddressName)
{
    string addType = "";
    string addValue = "";
    foreach (var item in AddressName)
    {
        if (char.IsLetter(item))
        {
            addType += item;
        }
        else
        {
            addValue += item;
        }
    }

    if (ModbusAddDic.ContainsKey(addType) == false)
    {
        throw new ArgumentOutOfRangeException("未查询到该地址:" + AddressName);
    }
    int v = ModbusAddDic[addType] + Convert.ToUInt16(addValue);
    if (addType == "X" || addType == "Y")
    {

        v = ModbusAddDic[addType] + Convert.ToUInt16(addValue, 8);
    }

    return (ushort)v;


}
```
## 西门子PLC 协议配置
```csharp
 // 配置S7连接参数
 commService.Protocols.Add("SiemensS7", new S7Protocol());
 commService.ConfigureProtocol("SiemensS7", new Dictionary<string, object>
     {
         { "IP", "127.0.0.1" },
         { "Pord", 503},
         { "Rack", 0 },
         { "Slot", 1 },
         { "CpuType", S7.Net.CpuType.S71200 }
     });
```
## 获取连接状态
```csharp
var bo1= commService.Protocols["SiemensS7"].IsConnected;
var bo2 = commService.Protocols["ModbusTCP"].IsConnected;
```
## 读取数据
**变量地址定义时尽量集中，实现批量读取，提高轮询效率
### 1 添加变量到集合
```csharp
 //添加西门子变量示例
commService.Variables.Add(new Variable
{
    Name = "SiemensS7test1",
    Address = "DB1.DBX0.1",
    DataType = DataTypeVariable.Bool,
    ProtocolName = "SiemensS7"
});

commService.Variables.Add(new Variable
{
    Name = "SiemensS7test2",
    Address = "DB1.DBW4",
    DataType = DataTypeVariable.Short,
    ProtocolName = "SiemensS7"
});

commService.Variables.Add(new Variable
{
    Name = "SiemensS7test3",
    Address = "DB1.DBD30",
    DataType = DataTypeVariable.Int32,
    ProtocolName = "SiemensS7"
});

commService.Variables.Add(new Variable
{
    Name = "SiemensS7test4",
    Address = "DB1.DBD20",
    DataType = DataTypeVariable.Float,
    ProtocolName = "SiemensS7"
});

//添加modus变量示例
commService.Variables.Add(new Variable
{
    Name = "ModbusTest1",
    Address = "0",
    DataType = DataTypeVariable.Bool,
    ProtocolName = "ModbusTCP",

});

commService.Variables.Add(new Variable
{
    Name = "ModbusTest2",
    Address = "10",
    DataType = DataTypeVariable.Short,
    ProtocolName = "ModbusTCP",

});

commService.Variables.Add(new Variable
{
    Name = "ModbusTest3",
    Address = "20",
    DataType = DataTypeVariable.Int32,
    ProtocolName = "ModbusTCP",

});

commService.Variables.Add(new Variable
{
    Name = "ModbusTest4",
    Address = "30",
    DataType = DataTypeVariable.Float,
    ProtocolName = "ModbusTCP",

});
```
### 2 启动轮询
```csharp
  commService.StartPolling(100);
```
### 3 订阅值改变事件
```csharp
 foreach(var v in commService.Variables)
 {
     v.PropertyChanged+= Variable_PropertyChanged;
     Console.WriteLine("订阅数据："+v.ToString());
 }
void Variable_PropertyChanged(object? sender, System.ComponentModel.PropertyChangedEventArgs e)
{
    

    var var = (Variable)sender;
    Console.WriteLine($"值变更[{DateTime.Now}] {var.ToString()}");

}

```
## 单个写入
```csharp
commService.Write(commService.Variables[0]);
```
## 批量写入
```csharp
List<Variable> listvar = new List<Variable>();
listvar.Add(commService.Variables[0]);
listvar[0].SetValue=true; 
listvar.Add(commService.Variables[1]);
listvar[0].SetValue = 1;
listvar.Add(commService.Variables[2]);
listvar[0].SetValue = 23;
listvar.Add(commService.Variables[3]);
listvar[0].SetValue = 1.55;
commService.Write(listvar);
```
## 获取日志信息
```csharp
commService.LogEvent += CommService_LogEventHandler;
void CommService_LogEventHandler(object sender, LogEventArgs logEventArgs)
{

    Console.WriteLine(logEventArgs.ToString());
}
```




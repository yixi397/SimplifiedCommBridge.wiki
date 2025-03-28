# 通讯协议初始化指南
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
### ModbusTCP构造函数
```csharp
//在构造modbus协议时可以传入地址转换方法，比如将plc地址X0转换为对应的modbusTCP地址，这样在定义
变量的时候会方便很多
commService.Protocols = new Dictionary<string, ICommunicationProtocol>(GetModbusAddress);
//汇川H5U地址转换为modbus地址示例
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





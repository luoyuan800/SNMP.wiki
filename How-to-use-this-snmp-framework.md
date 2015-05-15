All the snmp data you want to collect will be set in a bean object which name as Device
Create a Device object and set those oid you want to collect

    Device device = new Device("127.0.0.1");
    TableOid table = new TableOid("1.3.6.1.2.1.2.2", "1.3.6.1.2.1.2.2.1.2","1.3.6.1.2.1.2.2.1.5","1.3.6.1.2.1.2.2.1.3");
    device.addOids(table);
    Oid oid = new Oid("1.3.6.1.2.1.2.1");
    device.addOids(oid);
    SNMPParameter parameter = new SNMPParameter();
    parameter.setCommunity("public");
    parameter.setPort(161);
    parameter.setVersion(SNMPVersion.V1);
    device.initDevice(parameter);
    device.doCollection();

You can get the oid value by use 'Oid.getValue()'
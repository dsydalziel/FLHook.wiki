Most plugins have their own copies of PluginUtilities.cpp and PluginUtilities.h, some of them are different, some contain old code - it drives me nuts just knowing about it. So here's the plan:

  1. [Create a shared PluginUtilities project in the solution](#s1)
  1. [Audit all the copies of both files to find what's actually different](#s2)
  1. [Add a reference to the shared project from each plugin that uses the utilities] (#s4)
  1. [Remove local plugin copies of PluginUtilities.cpp and PluginUtilities.h] (#s5)

---
### Create a shared PluginUtilities project in the solution <a id="s1"></a>

  * [Created shared PluginUtilities project](https://github.com/dsydalziel/FLHook/commit/50819cb889ce054ebe746ca6ebf566c715ea8866)

Using the information in the table below (and other observations made while doing the work), a consolidated common set of functions used across various plugins has been produced. Functions with minor/meaningless differences (such as args/vars called client as opposed to iClientID) have been merged. 

### Audit all the copies of both files to find what's actually different <a id="s2"></a>
A preliminary function audit has been completed. Here are the results:

| MD5 sum of function | Plugin | Function declaration |
| ------------------- | ------ | ---------------------|
|b266ab0e375bce5410ffc0a84172ed1f|cloak_plugin|bool GetUserFilePath(string &path, const wstring &wscCharname, const string &extension)|
|b266ab0e375bce5410ffc0a84172ed1f|minecontrol_plugin|bool GetUserFilePath(string &path, const wstring &wscCharname, const string &extension)|
|b266ab0e375bce5410ffc0a84172ed1f|mobiledocking_plugin|bool GetUserFilePath(string &path, const wstring &wscCharname, const string &extension)|
|b266ab0e375bce5410ffc0a84172ed1f|old_event_plugin|bool GetUserFilePath(string &path, const wstring &wscCharname, const string &extension)|
|b266ab0e375bce5410ffc0a84172ed1f|playercntl_plugin|bool GetUserFilePath(string &path, const wstring &wscCharname, const string &extension)|
|||
|95bb57addc21360635c3e3670bdaaadb|alley|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|autobuy|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|base_plugin|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|commoditylimit|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|event|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|JSONBuddy|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|MarketFucker|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|npc_control|bool IsInRange(uint client, float fDistance)|
|95bb57addc21360635c3e3670bdaaadb|__PLUGIN_TEMPLATE|bool IsInRange(uint client, float fDistance)|
|||
|95833687dc90fe0f45307025676d452d|cloak_plugin|bool IsInRange(uint iClientID, float fDistance)|
|95833687dc90fe0f45307025676d452d|minecontrol_plugin|bool IsInRange(uint iClientID, float fDistance)|
|95833687dc90fe0f45307025676d452d|mobiledocking_plugin|bool IsInRange(uint iClientID, float fDistance)|
|95833687dc90fe0f45307025676d452d|old_event_plugin|bool IsInRange(uint iClientID, float fDistance)|
|95833687dc90fe0f45307025676d452d|playercntl_plugin|bool IsInRange(uint iClientID, float fDistance)|
|||
|1ca6d330757a26916dc4f7684c5c6892|alley|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|autobuy|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|base_plugin|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|commoditylimit|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|event|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|JSONBuddy|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|MarketFucker|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|npc_control|CAccount* HkGetAccountByClientID(uint **client**)|
|1ca6d330757a26916dc4f7684c5c6892|__PLUGIN_TEMPLATE|CAccount* HkGetAccountByClientID(uint **client**)|
|||
|1f3e54945e43385f97bae64b957f5eed|cloak_plugin|CAccount* HkGetAccountByClientID(uint iClientID)|
|1f3e54945e43385f97bae64b957f5eed|minecontrol_plugin|CAccount* HkGetAccountByClientID(uint iClientID)|
|1f3e54945e43385f97bae64b957f5eed|mobiledocking_plugin|CAccount* HkGetAccountByClientID(uint iClientID)|
|1f3e54945e43385f97bae64b957f5eed|old_event_plugin|CAccount* HkGetAccountByClientID(uint iClientID)|
|1f3e54945e43385f97bae64b957f5eed|playercntl_plugin|CAccount* HkGetAccountByClientID(uint iClientID)|
|||
|18956c90acec981b4c3d3c90ca2b80ca|alley|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|autobuy|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|base_plugin|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|commoditylimit|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|event|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|JSONBuddy|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|MarketFucker|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|npc_control|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|playercntl_plugin|float degrees( float rad )|
|18956c90acec981b4c3d3c90ca2b80ca|__PLUGIN_TEMPLATE|float degrees( float rad )|
|||
|afa3109d8832887f6fa61de8098b4c10|minecontrol_plugin|float HkDistance3DByShip(uint iShip1, uint iShip2)|
|afa3109d8832887f6fa61de8098b4c10|mobiledocking_plugin|float HkDistance3DByShip(uint iShip1, uint iShip2)|
|||
|192405ca39954fd5fbb732c1a8fc4a4b|alley|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|autobuy|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|base_plugin|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|cloak_plugin|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|commoditylimit|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|event|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|JSONBuddy|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|MarketFucker|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|minecontrol_plugin|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|mobiledocking_plugin|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|npc_control|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|old_event_plugin|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|playercntl_plugin|float HkDistance3D(Vector v1, Vector v2)|
|192405ca39954fd5fbb732c1a8fc4a4b|__PLUGIN_TEMPLATE|float HkDistance3D(Vector v1, Vector v2)|
|||
|b92b440715dde91162f8529de11c2f9d|cloak_plugin|HK_ERROR HkAddEquip(const wstring &wscCharname, uint iGoodID, const string &scHardpoint)|
|b92b440715dde91162f8529de11c2f9d|mobiledocking_plugin|HK_ERROR HkAddEquip(const wstring &wscCharname, uint iGoodID, const string &scHardpoint)|
|b92b440715dde91162f8529de11c2f9d|old_event_plugin|HK_ERROR HkAddEquip(const wstring &wscCharname, uint iGoodID, const string &scHardpoint)|
|b92b440715dde91162f8529de11c2f9d|playercntl_plugin|HK_ERROR HkAddEquip(const wstring &wscCharname, uint iGoodID, const string &scHardpoint)|
|||
|2cbe2009f58b788456043fe69bd53c99|minecontrol_plugin|HK_ERROR HkAddEquip(const wstring &wscCharname, uint iGoodID, const string &scHardpoint, bool bMounted)|
|||
|e072e0174b3279a5d4744614f9757ad8|minecontrol_plugin|HK_ERROR HkAntiCheat(const wstring &wscCharname)|
|||
|d0d15fa9063781dcbf96fb00684c6773|old_event_plugin|HK_ERROR HkAntiCheat(uint iClientID)|
|d0d15fa9063781dcbf96fb00684c6773|playercntl_plugin|HK_ERROR HkAntiCheat(uint iClientID)|
|||
|6a46eb99e609c2fe39e82114306988ab|cloak_plugin|HK_ERROR HkAntiCheat(UINT iClientID)|
|6a46eb99e609c2fe39e82114306988ab|mobiledocking_plugin|HK_ERROR HkAntiCheat(UINT iClientID)|
|||
|40973e66e23c5a9372fd3b18128c8b75|cloak_plugin|HK_ERROR HkDeleteCharacter(CAccount *acc, wstring &wscCharname)|
|40973e66e23c5a9372fd3b18128c8b75|minecontrol_plugin|HK_ERROR HkDeleteCharacter(CAccount *acc, wstring &wscCharname)|
|40973e66e23c5a9372fd3b18128c8b75|mobiledocking_plugin|HK_ERROR HkDeleteCharacter(CAccount *acc, wstring &wscCharname)|
|40973e66e23c5a9372fd3b18128c8b75|old_event_plugin|HK_ERROR HkDeleteCharacter(CAccount *acc, wstring &wscCharname)|
|40973e66e23c5a9372fd3b18128c8b75|playercntl_plugin|HK_ERROR HkDeleteCharacter(CAccount *acc, wstring &wscCharname)|
|||
|4828aca43c534ad9f5c25038e49ebced|alley|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|autobuy|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|base_plugin|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|cloak_plugin|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|commoditylimit|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|event|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|JSONBuddy|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|MarketFucker|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|minecontrol_plugin|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|mobiledocking_plugin|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|npc_control|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|old_event_plugin|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|playercntl_plugin|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|4828aca43c534ad9f5c25038e49ebced|__PLUGIN_TEMPLATE|HK_ERROR HkFMsgEncodeMsg(const wstring &wscMessage, char *szBuf, uint iSize, uint &iRet)|
|||
|3b265f900eac41acfc679a514fbdc201|alley|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|autobuy|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|base_plugin|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|commoditylimit|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|event|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|JSONBuddy|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|MarketFucker|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|npc_control|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|3b265f900eac41acfc679a514fbdc201|__PLUGIN_TEMPLATE|HK_ERROR HkGetOnLineTime(const wstring &charname, int &iSecs)|
|||
|aa052ae19a51b98dd424e8e9986027a2|cloak_plugin|HK_ERROR HkGetOnLineTime(const wstring &wscCharname, int &iSecs)|
|aa052ae19a51b98dd424e8e9986027a2|minecontrol_plugin|HK_ERROR HkGetOnLineTime(const wstring &wscCharname, int &iSecs)|
|aa052ae19a51b98dd424e8e9986027a2|mobiledocking_plugin|HK_ERROR HkGetOnLineTime(const wstring &wscCharname, int &iSecs)|
|aa052ae19a51b98dd424e8e9986027a2|old_event_plugin|HK_ERROR HkGetOnLineTime(const wstring &wscCharname, int &iSecs)|
|aa052ae19a51b98dd424e8e9986027a2|playercntl_plugin|HK_ERROR HkGetOnLineTime(const wstring &wscCharname, int &iSecs)|
|||
|f08899e5f7db2c21e275608cf285d85b|alley|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|autobuy|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|base_plugin|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|commoditylimit|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|event|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|JSONBuddy|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|MarketFucker|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|npc_control|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|f08899e5f7db2c21e275608cf285d85b|__PLUGIN_TEMPLATE|HK_ERROR HkGetRank(const wstring &charname, int &iRank)|
|||
|4c9369d9c0f01580afbd3dc1dbb0fd1a|cloak_plugin|HK_ERROR HkGetRank(const wstring &wscCharname, int &iRank)|
|4c9369d9c0f01580afbd3dc1dbb0fd1a|minecontrol_plugin|HK_ERROR HkGetRank(const wstring &wscCharname, int &iRank)|
|4c9369d9c0f01580afbd3dc1dbb0fd1a|mobiledocking_plugin|HK_ERROR HkGetRank(const wstring &wscCharname, int &iRank)|
|4c9369d9c0f01580afbd3dc1dbb0fd1a|old_event_plugin|HK_ERROR HkGetRank(const wstring &wscCharname, int &iRank)|
|4c9369d9c0f01580afbd3dc1dbb0fd1a|playercntl_plugin|HK_ERROR HkGetRank(const wstring &wscCharname, int &iRank)|
|||
|8c2925ad1636ac6b393986710348c246|old_event_plugin|HK_ERROR HKGetShipValue(const wstring &wscCharname, float &fValue)|
|8c2925ad1636ac6b393986710348c246|playercntl_plugin|HK_ERROR HKGetShipValue(const wstring &wscCharname, float &fValue)|
|||
|f9b87a428438887fad3570a042cbdeed|alley|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|autobuy|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|base_plugin|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|commoditylimit|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|event|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|JSONBuddy|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|MarketFucker|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|npc_control|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|f9b87a428438887fad3570a042cbdeed|__PLUGIN_TEMPLATE|HK_ERROR HkInstantDock(uint **client**, uint iDockObj)|
|||
|b84ab554630e5b26fde7d4f84bcec19f|cloak_plugin|HK_ERROR HkInstantDock(uint iClientID, uint iDockObj)|
|b84ab554630e5b26fde7d4f84bcec19f|minecontrol_plugin|HK_ERROR HkInstantDock(uint iClientID, uint iDockObj)|
|b84ab554630e5b26fde7d4f84bcec19f|mobiledocking_plugin|HK_ERROR HkInstantDock(uint iClientID, uint iDockObj)|
|b84ab554630e5b26fde7d4f84bcec19f|old_event_plugin|HK_ERROR HkInstantDock(uint iClientID, uint iDockObj)|
|b84ab554630e5b26fde7d4f84bcec19f|playercntl_plugin|HK_ERROR HkInstantDock(uint iClientID, uint iDockObj)|
|||
|2d7b2111448d4c323b02c3809d574946|cloak_plugin|HK_ERROR HkNewCharacter(CAccount *acc, wstring &wscCharname)|
|**1f1102b7246f5557e3e451017931ce15**|minecontrol_plugin|HK_ERROR HkNewCharacter(CAccount *acc, wstring &wscCharname)|
|2d7b2111448d4c323b02c3809d574946|mobiledocking_plugin|HK_ERROR HkNewCharacter(CAccount *acc, wstring &wscCharname)|
|2d7b2111448d4c323b02c3809d574946|old_event_plugin|HK_ERROR HkNewCharacter(CAccount *acc, wstring &wscCharname)|
|**afc11596b4ecac7c9374ade75c404ac2**|playercntl_plugin|HK_ERROR HkNewCharacter(CAccount *acc, wstring &wscCharname)|
|||
|72fe72056556d1235f2889666fa49189|minecontrol_plugin|HMODULE GetModuleAddr(uint iAddr)|
|72fe72056556d1235f2889666fa49189|old_event_plugin|HMODULE GetModuleAddr(uint iAddr)|
|72fe72056556d1235f2889666fa49189|playercntl_plugin|HMODULE GetModuleAddr(uint iAddr)|
|||
|5e68ee9e58e514a3106171ae1d4f5398|alley|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|autobuy|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|base_plugin|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|cloak_plugin|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|commoditylimit|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|event|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|JSONBuddy|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|MarketFucker|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|minecontrol_plugin|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|mobiledocking_plugin|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|npc_control|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|old_event_plugin|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|playercntl_plugin|int ToInt(const string &scStr)|
|5e68ee9e58e514a3106171ae1d4f5398|__PLUGIN_TEMPLATE|int ToInt(const string &scStr)|
|||
|6ccba996e9a9e026c80ff256c55b580b|alley|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|autobuy|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|base_plugin|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|cloak_plugin|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|commoditylimit|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|event|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|JSONBuddy|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|MarketFucker|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|minecontrol_plugin|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|mobiledocking_plugin|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|npc_control|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|old_event_plugin|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|playercntl_plugin|Quaternion HkMatrixToQuaternion(Matrix m)|
|6ccba996e9a9e026c80ff256c55b580b|__PLUGIN_TEMPLATE|Quaternion HkMatrixToQuaternion(Matrix m)|
|||
|baf172bdd3f3c00e6e7d658b3d0bcc10|alley|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|autobuy|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|base_plugin|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|cloak_plugin|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|commoditylimit|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|event|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|JSONBuddy|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|MarketFucker|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|minecontrol_plugin|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|mobiledocking_plugin|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|npc_control|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|old_event_plugin|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|playercntl_plugin|string GetParam(string scLine, char cSplitChar, uint iPos)|
|baf172bdd3f3c00e6e7d658b3d0bcc10|__PLUGIN_TEMPLATE|string GetParam(string scLine, char cSplitChar, uint iPos)|
|||
|be02d1a6359fcae2dd172923dd4a2b11|alley|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|autobuy|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|base_plugin|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|commoditylimit|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|event|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|JSONBuddy|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|MarketFucker|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|npc_control|string GetUserFilePath(const wstring &charname)|
|be02d1a6359fcae2dd172923dd4a2b11|__PLUGIN_TEMPLATE|string GetUserFilePath(const wstring &charname)|
|||
|7a43c4cd2413afa4c0ea9d517ec84556|cloak_plugin|string GetUserFilePath(const wstring &wscCharname, const string &scExtension)|
|7a43c4cd2413afa4c0ea9d517ec84556|minecontrol_plugin|string GetUserFilePath(const wstring &wscCharname, const string &scExtension)|
|7a43c4cd2413afa4c0ea9d517ec84556|mobiledocking_plugin|string GetUserFilePath(const wstring &wscCharname, const string &scExtension)|
|7a43c4cd2413afa4c0ea9d517ec84556|old_event_plugin|string GetUserFilePath(const wstring &wscCharname, const string &scExtension)|
|7a43c4cd2413afa4c0ea9d517ec84556|playercntl_plugin|string GetUserFilePath(const wstring &wscCharname, const string &scExtension)|
|||
|7a69d7031108c70bdf58499623a1c2d2|mobiledocking_plugin|string HkGetPlayerSystemS(uint iClientID)|
|||
|e1efded778afbddb33ee2d79b22708be|alley|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|autobuy|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|base_plugin|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|cloak_plugin|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|commoditylimit|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|event|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|JSONBuddy|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|MarketFucker|string itohexs(uint value)|
|**cfc61efce6495d4c68de332f15d89865**|minecontrol_plugin|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|mobiledocking_plugin|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|npc_control|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|old_event_plugin|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|playercntl_plugin|string itohexs(uint value)|
|e1efded778afbddb33ee2d79b22708be|__PLUGIN_TEMPLATE|string itohexs(uint value)|
|||
|abb8fbef4020bf47f473d47065047aa5|alley|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|autobuy|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|base_plugin|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|cloak_plugin|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|commoditylimit|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|event|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|JSONBuddy|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|MarketFucker|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|minecontrol_plugin|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|mobiledocking_plugin|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|npc_control|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|old_event_plugin|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|playercntl_plugin|string Trim(string scIn)|
|abb8fbef4020bf47f473d47065047aa5|__PLUGIN_TEMPLATE|string Trim(string scIn)|
|||
|2720baef06c4ad5b0f9c970f006098c2|alley|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|autobuy|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|base_plugin|uint HkGetClientIDFromArg(const wstring &wscArg)|
|**b73b5e80d33b9c2deec53c028f46da9c**|cloak_plugin|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|commoditylimit|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|event|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|JSONBuddy|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|MarketFucker|uint HkGetClientIDFromArg(const wstring &wscArg)|
|**b73b5e80d33b9c2deec53c028f46da9c**|minecontrol_plugin|uint HkGetClientIDFromArg(const wstring &wscArg)|
|**b73b5e80d33b9c2deec53c028f46da9c**|mobiledocking_plugin|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|npc_control|uint HkGetClientIDFromArg(const wstring &wscArg)|
|**b73b5e80d33b9c2deec53c028f46da9c**|old_event_plugin|uint HkGetClientIDFromArg(const wstring &wscArg)|
|**b73b5e80d33b9c2deec53c028f46da9c**|playercntl_plugin|uint HkGetClientIDFromArg(const wstring &wscArg)|
|2720baef06c4ad5b0f9c970f006098c2|__PLUGIN_TEMPLATE|uint HkGetClientIDFromArg(const wstring &wscArg)|
|||
|1bcd85f0eabe17bdce88a6d995e3b61c|old_event_plugin|uint ToUInt(const wstring &wscStr)|
|1bcd85f0eabe17bdce88a6d995e3b61c|playercntl_plugin|uint ToUInt(const wstring &wscStr)|
|||
|231352adb2c5894dc468be4a2113c4d5|alley|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|autobuy|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|base_plugin|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|commoditylimit|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|event|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|JSONBuddy|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|MarketFucker|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|npc_control|Vector MatrixToEuler(const Matrix& mat)|
|**c448692e94b4981f2ec01c9a14a677d8**|playercntl_plugin|Vector MatrixToEuler(const Matrix& mat)|
|231352adb2c5894dc468be4a2113c4d5|__PLUGIN_TEMPLATE|Vector MatrixToEuler(const Matrix& mat)|
|||
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|alley|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|autobuy|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|base_plugin|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|commoditylimit|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|event|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|JSONBuddy|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|MarketFucker|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|npc_control|void BaseLogging(const char *szString, ...)|
|baaf8fe3b1b16e721a2d3a7ffa22f4c1|__PLUGIN_TEMPLATE|void BaseLogging(const char *szString, ...)|
|||
|dc11a9f071e8cc3a96a5a3f5e2c3688c|cloak_plugin|void FormatSendChat(uint iToClientID, const wstring &wscSender, const wstring &wscText, const wstring &wscTextColor)|
|dc11a9f071e8cc3a96a5a3f5e2c3688c|minecontrol_plugin|void FormatSendChat(uint iToClientID, const wstring &wscSender, const wstring &wscText, const wstring &wscTextColor)|
|dc11a9f071e8cc3a96a5a3f5e2c3688c|mobiledocking_plugin|void FormatSendChat(uint iToClientID, const wstring &wscSender, const wstring &wscText, const wstring &wscTextColor)|
|**11a839ea8c4f490887ee0c05bdbc03e3**|old_event_plugin|void FormatSendChat(uint iToClientID, const wstring &wscSender, const wstring &wscText, const wstring &wscTextColor)|
|dc11a9f071e8cc3a96a5a3f5e2c3688c|playercntl_plugin|void FormatSendChat(uint iToClientID, const wstring &wscSender, const wstring &wscText, const wstring &wscTextColor)|
|||
|3d7cc840ec7a7c5e5e8102f760af74c0|alley|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|autobuy|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|base_plugin|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|commoditylimit|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|event|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|JSONBuddy|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|MarketFucker|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|npc_control|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|3d7cc840ec7a7c5e5e8102f760af74c0|__PLUGIN_TEMPLATE|void HkChangeIDSString(uint **client**, uint ids, const wstring &text)|
|||
|5e9214ef2358e1f750b5d0d04acd9412|cloak_plugin|void HkChangeIDSString(uint iClientID, uint ids, const wstring &text)|
|5e9214ef2358e1f750b5d0d04acd9412|minecontrol_plugin|void HkChangeIDSString(uint iClientID, uint ids, const wstring &text)|
|5e9214ef2358e1f750b5d0d04acd9412|mobiledocking_plugin|void HkChangeIDSString(uint iClientID, uint ids, const wstring &text)|
|5e9214ef2358e1f750b5d0d04acd9412|old_event_plugin|void HkChangeIDSString(uint iClientID, uint ids, const wstring &text)|
|5e9214ef2358e1f750b5d0d04acd9412|playercntl_plugin|void HkChangeIDSString(uint iClientID, uint ids, const wstring &text)|
|||
|9fd8accbdc7820b93424411d46d954ef|alley|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|autobuy|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|base_plugin|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|commoditylimit|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|event|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|JSONBuddy|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|MarketFucker|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|npc_control|void HkDelayedKick(uint client, uint secs)|
|9fd8accbdc7820b93424411d46d954ef|__PLUGIN_TEMPLATE|void HkDelayedKick(uint client, uint secs)|
|||
|**467aa783e824860f9b16957d1e843d32**|cloak_plugin|void HkDelayedKick(uint iClientID, uint secs)|
|**467aa783e824860f9b16957d1e843d32**|minecontrol_plugin|void HkDelayedKick(uint iClientID, uint secs)|
|94fecac55450541ff8fd43fca9c552e0|mobiledocking_plugin|void HkDelayedKick(uint iClientID, uint secs)|
|94fecac55450541ff8fd43fca9c552e0|old_event_plugin|void HkDelayedKick(uint iClientID, uint secs)|
|94fecac55450541ff8fd43fca9c552e0|playercntl_plugin|void HkDelayedKick(uint iClientID, uint secs)|
|||
|8a1b9248f4a24ed79af052de464e387e|alley|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|autobuy|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|base_plugin|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|commoditylimit|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|event|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|JSONBuddy|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|MarketFucker|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|npc_control|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|8a1b9248f4a24ed79af052de464e387e|__PLUGIN_TEMPLATE|void HkRelocateClient(uint **client**, Vector vDestination, Matrix mOrientation)|
|||
|1e79c51e5d73dca93b53b42cd0acd767|cloak_plugin|void HkRelocateClient(uint iClientID, Vector vDestination, Matrix mOrientation)|
|1e79c51e5d73dca93b53b42cd0acd767|minecontrol_plugin|void HkRelocateClient(uint iClientID, Vector vDestination, Matrix mOrientation)|
|1e79c51e5d73dca93b53b42cd0acd767|mobiledocking_plugin|void HkRelocateClient(uint iClientID, Vector vDestination, Matrix mOrientation)|
|1e79c51e5d73dca93b53b42cd0acd767|old_event_plugin|void HkRelocateClient(uint iClientID, Vector vDestination, Matrix mOrientation)|
|1e79c51e5d73dca93b53b42cd0acd767|playercntl_plugin|void HkRelocateClient(uint iClientID, Vector vDestination, Matrix mOrientation)|
|||
|**ce57b6a9a9e7363a62b96276fd8373ea**|old_event_plugin|void HkSaveChar(uint iClientID)|
|**9245ef30cbdd03654933a7d92752af34**|playercntl_plugin|void HkSaveChar(uint iClientID)|
|||
|d66884769ce72858cef78390ecfde382|alley|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|autobuy|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|base_plugin|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|commoditylimit|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|event|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|JSONBuddy|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|MarketFucker|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|npc_control|void HkTempBan(uint **client**, uint iDuration)|
|d66884769ce72858cef78390ecfde382|__PLUGIN_TEMPLATE|void HkTempBan(uint **client**, uint iDuration)|
|||
|6098d7dd351e101968ffa16f598a48e6|cloak_plugin|void HkTempBan(uint iClientID, uint iDuration)|
|6098d7dd351e101968ffa16f598a48e6|minecontrol_plugin|void HkTempBan(uint iClientID, uint iDuration)|
|6098d7dd351e101968ffa16f598a48e6|mobiledocking_plugin|void HkTempBan(uint iClientID, uint iDuration)|
|6098d7dd351e101968ffa16f598a48e6|old_event_plugin|void HkTempBan(uint iClientID, uint iDuration)|
|6098d7dd351e101968ffa16f598a48e6|playercntl_plugin|void HkTempBan(uint iClientID, uint iDuration)|
|||
|22066380b59b23fd1576688955162132|alley|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|autobuy|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|base_plugin|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|commoditylimit|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|event|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|JSONBuddy|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|MarketFucker|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|npc_control|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|22066380b59b23fd1576688955162132|__PLUGIN_TEMPLATE|void ini_get_wstring(INI_Reader &ini, wstring &wscValue)|
|||
|d9250e276e47e5a5f878fa6deb89dcd0|alley|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|autobuy|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|base_plugin|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|commoditylimit|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|event|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|JSONBuddy|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|MarketFucker|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|npc_control|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|d9250e276e47e5a5f878fa6deb89dcd0|__PLUGIN_TEMPLATE|void ini_write_wstring(FILE *file, const string &parmname, wstring &in)|
|||
|8217d7492be18052e204934926f09f71|playercntl_plugin|void PMLogging(const char *szString, ...)|
|||
|68f23f4111448cbf8796bd760daeda40|alley|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|autobuy|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|base_plugin|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|commoditylimit|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|event|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|JSONBuddy|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|MarketFucker|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|npc_control|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|68f23f4111448cbf8796bd760daeda40|__PLUGIN_TEMPLATE|void PrintLocalUserCmdText(uint **client**, const wstring &wscMsg, float fDistance)|
|||
|e7cccc5f875ad972e5824aebc8b8c88a|cloak_plugin|void PrintLocalUserCmdText(uint iClientID, const wstring &wscMsg, float fDistance)|
|e7cccc5f875ad972e5824aebc8b8c88a|minecontrol_plugin|void PrintLocalUserCmdText(uint iClientID, const wstring &wscMsg, float fDistance)|
|e7cccc5f875ad972e5824aebc8b8c88a|mobiledocking_plugin|void PrintLocalUserCmdText(uint iClientID, const wstring &wscMsg, float fDistance)|
|e7cccc5f875ad972e5824aebc8b8c88a|old_event_plugin|void PrintLocalUserCmdText(uint iClientID, const wstring &wscMsg, float fDistance)|
|**9a2a8377fac627b30608c9dbf4e4db24**|playercntl_plugin|void PrintLocalUserCmdText(uint iClientID, const wstring &wscMsg, float fDistance)|
|||
|483f21353ff722872af70ed782454b1b|alley|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|autobuy|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|base_plugin|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|commoditylimit|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|event|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|JSONBuddy|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|MarketFucker|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|npc_control|void Rotate180(Matrix &rot)|
|483f21353ff722872af70ed782454b1b|__PLUGIN_TEMPLATE|void Rotate180(Matrix &rot)|
|||
|505ad17a33d1dfb06bb31dc165624612|cloak_plugin|void SendGroupChat(uint iFromClientID, const wstring &wscText)|
|**ea0ffaadf93b1d5cc9c8776f0d03e268**|minecontrol_plugin|void SendGroupChat(uint iFromClientID, const wstring &wscText)|
|505ad17a33d1dfb06bb31dc165624612|mobiledocking_plugin|void SendGroupChat(uint iFromClientID, const wstring &wscText)|
|505ad17a33d1dfb06bb31dc165624612|old_event_plugin|void SendGroupChat(uint iFromClientID, const wstring &wscText)|
|505ad17a33d1dfb06bb31dc165624612|playercntl_plugin|void SendGroupChat(uint iFromClientID, const wstring &wscText)|
|||
|bced5a926092721589c1534e0ec219fd|cloak_plugin|void SendLocalSystemChat(uint iFromClientID, const wstring &wscText)|
|bced5a926092721589c1534e0ec219fd|minecontrol_plugin|void SendLocalSystemChat(uint iFromClientID, const wstring &wscText)|
|bced5a926092721589c1534e0ec219fd|mobiledocking_plugin|void SendLocalSystemChat(uint iFromClientID, const wstring &wscText)|
|bced5a926092721589c1534e0ec219fd|old_event_plugin|void SendLocalSystemChat(uint iFromClientID, const wstring &wscText)|
|**09f0fc14417b9145ee4e742c8dc50b9f**|playercntl_plugin|void SendLocalSystemChat(uint iFromClientID, const wstring &wscText)|
|||
|7cb3953affc263d930e777c000caf2bb|cloak_plugin|void SendPrivateChat(uint iFromClientID, uint iToClientID, const wstring &wscText)|
|7cb3953affc263d930e777c000caf2bb|minecontrol_plugin|void SendPrivateChat(uint iFromClientID, uint iToClientID, const wstring &wscText)|
|7cb3953affc263d930e777c000caf2bb|mobiledocking_plugin|void SendPrivateChat(uint iFromClientID, uint iToClientID, const wstring &wscText)|
|7cb3953affc263d930e777c000caf2bb|old_event_plugin|void SendPrivateChat(uint iFromClientID, uint iToClientID, const wstring &wscText)|
|**b6da0f80242a9a7420f90cbb06ff336b**|playercntl_plugin|void SendPrivateChat(uint iFromClientID, uint iToClientID, const wstring &wscText)|
|||
|a12dfb7f8aafca105850e355eda53901|cloak_plugin|void SendSystemChat(uint iFromClientID, const wstring &wscText)|
|a12dfb7f8aafca105850e355eda53901|minecontrol_plugin|void SendSystemChat(uint iFromClientID, const wstring &wscText)|
|a12dfb7f8aafca105850e355eda53901|mobiledocking_plugin|void SendSystemChat(uint iFromClientID, const wstring &wscText)|
|a12dfb7f8aafca105850e355eda53901|old_event_plugin|void SendSystemChat(uint iFromClientID, const wstring &wscText)|
|a12dfb7f8aafca105850e355eda53901|playercntl_plugin|void SendSystemChat(uint iFromClientID, const wstring &wscText)|
|||
|78d7463f052720dbc673d00cdf839442|alley|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|autobuy|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|base_plugin|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|commoditylimit|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|event|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|JSONBuddy|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|MarketFucker|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|npc_control|void TranslateX(Vector &pos, Matrix &rot, float x)|
|78d7463f052720dbc673d00cdf839442|__PLUGIN_TEMPLATE|void TranslateX(Vector &pos, Matrix &rot, float x)|
|||
|3310b5b2045135d57254bc40cc598d95|alley|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|autobuy|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|base_plugin|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|commoditylimit|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|event|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|JSONBuddy|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|MarketFucker|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|npc_control|void TranslateY(Vector &pos, Matrix &rot, float y)|
|3310b5b2045135d57254bc40cc598d95|__PLUGIN_TEMPLATE|void TranslateY(Vector &pos, Matrix &rot, float y)|
|||
|aa9cef811477b9860576821d16b1831e|alley|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|autobuy|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|base_plugin|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|commoditylimit|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|event|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|JSONBuddy|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|MarketFucker|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|npc_control|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|aa9cef811477b9860576821d16b1831e|__PLUGIN_TEMPLATE|void TranslateZ(Vector &pos, Matrix &rot, float z)|
|||
|2ee735627e88a1636b657aec66ed54af|playercntl_plugin|void WriteMiniDump(struct _EXCEPTION_POINTERS *pExceptionInfo)|
|||
|976837450710016b5539d18bb2e06552|alley|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|autobuy|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|base_plugin|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|commoditylimit|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|event|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|JSONBuddy|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|MarketFucker|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|npc_control|wstring GetLocation(unsigned int **client**)|
|976837450710016b5539d18bb2e06552|__PLUGIN_TEMPLATE|wstring GetLocation(unsigned int **client**)|
|||
|**3dc8d506c11086b09881fdc75d9cdadc**|cloak_plugin|wstring GetLocation(unsigned int iClientID)|
|**3ce000a7fccde7d59824623b43c996a7**|minecontrol_plugin|wstring GetLocation(unsigned int iClientID)|
|**3dc8d506c11086b09881fdc75d9cdadc**|mobiledocking_plugin|wstring GetLocation(unsigned int iClientID)|
|**e1b39778fc358cd76a869a1d1f978437**|old_event_plugin|wstring GetLocation(unsigned int iClientID)|
|**e1b39778fc358cd76a869a1d1f978437**|playercntl_plugin|wstring GetLocation(unsigned int iClientID)|
|||
|8470dd6a961217b858de1aa16638ee5c|alley|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|autobuy|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|base_plugin|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|cloak_plugin|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|commoditylimit|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|event|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|JSONBuddy|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|MarketFucker|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|minecontrol_plugin|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|mobiledocking_plugin|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|npc_control|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|old_event_plugin|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|playercntl_plugin|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|8470dd6a961217b858de1aa16638ee5c|__PLUGIN_TEMPLATE|wstring GetParamToEnd(const wstring &wscLine, wchar_t wcSplitChar, uint iPos)|
|||
|ffa78fa396011409ee6e160e48947b89|alley|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|autobuy|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|base_plugin|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|cloak_plugin|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|commoditylimit|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|event|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|JSONBuddy|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|MarketFucker|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|mobiledocking_plugin|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|npc_control|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|old_event_plugin|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|playercntl_plugin|wstring GetTimeString(bool bLocalTime)|
|ffa78fa396011409ee6e160e48947b89|__PLUGIN_TEMPLATE|wstring GetTimeString(bool bLocalTime)|
|||
|34efb3fc0f83df39f8bd00be114d3258|alley|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|autobuy|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|base_plugin|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|commoditylimit|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|event|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|JSONBuddy|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|MarketFucker|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|npc_control|wstring HkGetAccountIDByClientID(uint **client**)|
|34efb3fc0f83df39f8bd00be114d3258|__PLUGIN_TEMPLATE|wstring HkGetAccountIDByClientID(uint **client**)|
|||
|5481c0965b0f1e12915e783556f46613|cloak_plugin|wstring HkGetAccountIDByClientID(uint iClientID)|
|5481c0965b0f1e12915e783556f46613|minecontrol_plugin|wstring HkGetAccountIDByClientID(uint iClientID)|
|5481c0965b0f1e12915e783556f46613|mobiledocking_plugin|wstring HkGetAccountIDByClientID(uint iClientID)|
|5481c0965b0f1e12915e783556f46613|old_event_plugin|wstring HkGetAccountIDByClientID(uint iClientID)|
|**8c770343fb411888ec91bbba91f241cc**|playercntl_plugin|wstring HkGetAccountIDByClientID(uint iClientID)|
|||
|b9a62031b80a3e9c14da13c15f78f3c2|alley|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|autobuy|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|base_plugin|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|cloak_plugin|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|commoditylimit|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|event|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|JSONBuddy|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|MarketFucker|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|minecontrol_plugin|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|mobiledocking_plugin|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|npc_control|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|old_event_plugin|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|playercntl_plugin|wstring HkGetWStringFromIDS(uint iIDS)|
|b9a62031b80a3e9c14da13c15f78f3c2|__PLUGIN_TEMPLATE|wstring HkGetWStringFromIDS(uint iIDS)|
|||
|825c55c6c065030a687c10d2cebb8c67|alley|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|autobuy|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|base_plugin|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|cloak_plugin|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|commoditylimit|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|event|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|JSONBuddy|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|MarketFucker|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|minecontrol_plugin|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|mobiledocking_plugin|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|npc_control|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|old_event_plugin|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|playercntl_plugin|wstring Trim(wstring wscIn)|
|825c55c6c065030a687c10d2cebb8c67|__PLUGIN_TEMPLATE|wstring Trim(wstring wscIn)|
|||
|837c40c8a2598197ef0008265338282b|old_event_plugin|wstring VectorToSectorCoord(uint iSystemID, Vector vPos)|
|837c40c8a2598197ef0008265338282b|playercntl_plugin|wstring VectorToSectorCoord(uint iSystemID, Vector vPos)|

### Add a reference to the shared project from each plugin that uses the utilities <a id="s4"></a>

First the template plugin was done, as a test:
   * [Linked plugin template to PluginUtilities project](https://github.com/dsydalziel/FLHook/commit/fd7daad0ba43b5c7dee3f604f029153c7ee9f0ca)

As playercntl was the largest (and most finicky) plugin to migrate, it was done in isolation:
   * [Migrate playercntl plugin to shared PluginUtilities](https://github.com/dsydalziel/FLHook/commit/de8c571612a3f16b3885b92ddd037d46f8890778)

Duplicate definitions of functions were removed from mobiledocking, and it was migrated (along with some more plugins):
   * [Remove PluginUtilities functions from mobiledocking_plugin/SaveFiles.cpp](https://github.com/dsydalziel/FLHook/commit/2fc539e1723fe880bd9084641e7eea23154a179d)
   * [Migrate some of the other plugins to PluginUtilities](https://github.com/dsydalziel/FLHook/commit/a69d1167396ea95972cabbfbbf8925370de74ba1)
   * [Migrate the rest of the plugins to PluginUtilities](https://github.com/dsydalziel/FLHook/commit/7c1e3ef66464f8c906f3386036e418f3a10a3816)

### Remove local plugin copies of PluginUtilities.cpp and PluginUtilities.h <a id="s5"></a>

Local copies of PluginUtilities.cpp and PluginUtilities.h were removed in the migration commits listed above.
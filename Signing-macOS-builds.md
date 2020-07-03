## 1. Generate a self-signed certificate (optional)

**Note: This procedure should only be followed for development machines**

Create a new codesigning certificate:

1. Open the *Keychain Access* app
2. From the menu, select **Keychain Access**, **Certificate Assistant**, **Create a Certificate**
3. Select **Code Signing** from the **Certificate Type** list.
4. Click on **Create**, then **Done**

Set the self-signed certificate as trusted:

1. Locate the new certificate under **login**, **All Items**
2. Select **Get Info** from the Right-Click menu
3. Expand the **Trust** section
4. Select **Always Trust** from the **When using this certificate** list
5. Close the dialog to save the changes

**Note: Running a self-signed copy of the Zeek Agent requires System Integrity Protection to be disabled. Never use this kind of setup on a production machine!**

## 2. Listing signing identities

Use the following command to list the codesigning identities: `security find-identity -v -p codesigning`

Sample output:
```
$ security find-identity -v -p codesigning
  1) 28EEBDA82EFDF16CB493885D302A906674FB8287 "Self-signed Application"
     1 valid identities found
```

## 3. Select the codesign identity

**Note: If you are building through SSH, signing will fail unless the keychain has been explicitly unlocked. This operation can be performed with the following command:** `security unlock-keychain login.keychain`

When configuring the project with CMake, pass the following configuration setting:

`-DZEEK_AGENT_CODESIGN_IDENTITY:STRING=<IDENTITY>`.

Example:

`-DZEEK_AGENT_CODESIGN_IDENTITY:STRING=28EEBDA82EFDF16CB493885D302A906674FB8287`

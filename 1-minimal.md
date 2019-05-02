# Minimal Extension

|Tag|
|---|
|`1-minimal`|

Have you ever wondered what files are *really* necessary for a SAP Commerce extension?

The only really required file is: `extensioninfo.xml`

Obviously, this extension isn't really useful, as it contains nothing. But the
platform still recognizes it and you can run `ant` and/or start the platform
without any errors.

Using the `de.hybris.platform.jalo.extension.GenericManager` as `manager` in the 
`extensioninfo.xml` makes it possible to remove any of the usually generated,
but deprecated, jalo `...Manager` class.

#### See also

- [Jalo-Logic-Free Extensions](https://help.sap.com/viewer/b490bb4e85bc42a7aa09d513d0bcb18e/1811/en-US/71f40f847d034d289c365149848d4fde.html)
- [yvoid Extension Template](https://help.sap.com/viewer/b490bb4e85bc42a7aa09d513d0bcb18e/1811/en-US/4b3faececb3d440ca2469dcb1aa934f7.html)
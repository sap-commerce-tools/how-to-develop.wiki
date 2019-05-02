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


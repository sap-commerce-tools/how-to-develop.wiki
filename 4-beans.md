# Beans

|Tag|
|---|
|`4-beans`|

Now lets check how to best create new DTOs / beans with minimal effort.

Things to consider:

- Defining what attributes should be used for `equals` really helps.
  If there are no attributes defined for equals, you are stuck with the default
  java equals that compares the object identity

## How to: Add/Modify/Remove beans per extension

The [approach for item types](3-items) also applies for classes defined in `beans.xml`

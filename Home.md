## ITranslationProvider<T>
This type defines what a translator object must look like. A translator is basically a collection of translations and a key contract translation.

### KeyContract
Simply put a key contract is a matching collection of keys. Same in count and key names exactly! The API will throw an error if incoming translation data does not match the key contract.

![image](https://user-images.githubusercontent.com/23512394/226151740-8be612ee-2422-4150-b101-0653fb2828ba.png)

It is best to just use your "default" translation file as your key contract. See demo example for more details.

## Translator
A default implementation to manage a collection of translations. Custom translators can be built using the interface aforementioned. Add translations to the translator via the methods ***AddResourceForTranslation*** or ***AddResourcesForTranslation***.

### CurrentTranslations
A place holder for active translation object so that if may be easily referenced.

## Translation
***The magic class of the API***. The core idea here is that this object is a [DynamicObject](https://learn.microsoft.com/en-us/dotnet/api/system.dynamic.dynamicobject?view=net-7.0) so that it can have dynamic properties set on it. This is how I build the generic translation object that could have any key. 

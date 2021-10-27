[`< Back`](./)

---

# ILocalizedGroupDataItemRepository

Namespace: Jlw.Data.LocalizedContent

Interface ILocalizedGroupDataItemRepository
 Implements the Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedGroupDataItem, Jlw.Data.LocalizedContent.LocalizedGroupDataItem}

```csharp
public interface ILocalizedGroupDataItemRepository : Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedGroupDataItem, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedGroupDataItem, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]]
```

Implements IModularDataRepositoryBase&lt;ILocalizedGroupDataItem, LocalizedGroupDataItem&gt;

## Methods

### **GetDataTableList(LocalizedGroupDataItemDataTablesInput)**

Gets the data table list.

```csharp
object GetDataTableList(LocalizedGroupDataItemDataTablesInput o)
```

#### Parameters

`o` [LocalizedGroupDataItemDataTablesInput](./jlw.data.localizedcontent.localizedgroupdataitemdatatablesinput)<br>
The o.

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
System.Object.

### **GetItemValue&lt;T&gt;(String, String)**



```csharp
T GetItemValue<T>(string groupKey, string key)
```

#### Type Parameters

`T`<br>

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`key` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

T<br>

### **GetItems(String, String)**



```csharp
IEnumerable<ILocalizedGroupDataItem> GetItems(string groupKey, string language)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`language` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;ILocalizedGroupDataItem&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)

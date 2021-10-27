[`< Back`](./)

---

# LocalizedGroupDataItemRepository

Namespace: Jlw.Data.LocalizedContent

Class LocalizedGroupDataItemRepository.
 Implements the Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedGroupDataItem, Jlw.Data.LocalizedContent.LocalizedGroupDataItem}
 Implements the [ILocalizedGroupDataItemRepository](./jlw.data.localizedcontent.ilocalizedgroupdataitemrepository)

```csharp
public class LocalizedGroupDataItemRepository : Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedGroupDataItem, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedGroupDataItem, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedGroupDataItem, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedGroupDataItem, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], ILocalizedGroupDataItemRepository
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModularDataRepositoryBase&lt;ILocalizedGroupDataItem, LocalizedGroupDataItem&gt; → [LocalizedGroupDataItemRepository](./jlw.data.localizedcontent.localizedgroupdataitemrepository)<br>
Implements IModularDataRepositoryBase&lt;ILocalizedGroupDataItem, LocalizedGroupDataItem&gt;, [ILocalizedGroupDataItemRepository](./jlw.data.localizedcontent.ilocalizedgroupdataitemrepository)

## Constructors

### **LocalizedGroupDataItemRepository(IModularDbClient, String)**

Initializes a new instance of the [LocalizedGroupDataItemRepository](./jlw.data.localizedcontent.localizedgroupdataitemrepository) class.

```csharp
public LocalizedGroupDataItemRepository(IModularDbClient dbClient, string connString)
```

#### Parameters

`dbClient` IModularDbClient<br>
The database client.

`connString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The connection string.

## Methods

### **GetParamsForSql(ILocalizedGroupDataItem, String)**

Gets the parameters for SQL.

```csharp
protected IEnumerable<KeyValuePair<string, object>> GetParamsForSql(ILocalizedGroupDataItem o, string sSql)
```

#### Parameters

`o` [ILocalizedGroupDataItem](./jlw.data.localizedcontent.ilocalizedgroupdataitem)<br>
The o.

`sSql` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The s SQL.

#### Returns

[IEnumerable&lt;KeyValuePair&lt;String, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
IEnumerable<KeyValuePair<System.String, System.Object>>.

#### Exceptions

[NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/system.notimplementedexception)<br>
The method {typename}.{m.Name}({DataUtility.GetTypeArgs(m.GetParameters().Select(p => p.ParameterType).ToArray())}) is not implemented at this time.

### **GetDataTableList(LocalizedGroupDataItemDataTablesInput)**



```csharp
public object GetDataTableList(LocalizedGroupDataItemDataTablesInput o)
```

#### Parameters

`o` [LocalizedGroupDataItemDataTablesInput](./jlw.data.localizedcontent.localizedgroupdataitemdatatablesinput)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **GetItemValue&lt;T&gt;(String, String)**



```csharp
public T GetItemValue<T>(string groupKey, string key)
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
public IEnumerable<ILocalizedGroupDataItem> GetItems(string groupKey, string language)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`language` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;ILocalizedGroupDataItem&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)

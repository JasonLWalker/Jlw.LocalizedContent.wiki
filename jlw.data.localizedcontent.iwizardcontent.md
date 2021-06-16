[`< Back`](./)

---

# IWizardContent

Namespace: Jlw.Data.LocalizedContent

Interface IWizardContent

```csharp
public interface IWizardContent
```

## Properties

### **FormData**

Gets or sets the form data.

```csharp
public abstract object FormData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The form data.

### **FieldData**

Gets or sets the field data.

```csharp
public abstract object FieldData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The field data.

### **GroupKey**

Gets or sets the group key.

```csharp
public abstract string GroupKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

### **Heading**

Gets or sets the heading.

```csharp
public abstract string Heading { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The heading.

### **Body**

Gets or sets the body.

```csharp
public abstract string Body { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The body.

### **Buttons**

Gets or sets the buttons.

```csharp
public abstract IEnumerable<WizardButtonData> Buttons { get; set; }
```

#### Property Value

[IEnumerable&lt;WizardButtonData&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The buttons.

### **Forms**

Gets or sets the forms.

```csharp
public abstract IEnumerable<WizardFormData> Forms { get; set; }
```

#### Property Value

[IEnumerable&lt;WizardFormData&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The forms.

---

[`< Back`](./)

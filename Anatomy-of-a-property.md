A property that is going to set/get its values from a native control should have this format:

```csharp
		partial void NativeSetColor(TColor AColor);
		protected virtual void SetColor(TColor AColor)
		{
			NativeSetColor (AColor);
		}

		private TColor FColor;
		public TColor Color
		{
			get{
				return(FColor);
			}
			set{
				FColor = value;
				SetColor (value);	
			}
		}
```

* The private field for storage (private TColor FColor)
* The property itself, where:
  * The getter returns the private field
  * The setter sets the private field and calls a protected virtual method
* A protected virtual method, that calls the partial method
* A partial method starting with "Native", that should be implemented on the native partial class with conditional compilation

There are different scenarios when this construction can be changed:
* When the Native functionality cannot be implemented on the base class, don't write the Native method on the base class just override the virtual method on the native implementation of the classes you want


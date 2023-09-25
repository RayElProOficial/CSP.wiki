### Text struct (csp.CSPv)
```
public struct Text : IComparable, IEquatable<string>, IFormattable

StringValue : String<br>
Text : Constructor (String)<br>
Assign : Void (Text)<br>
Assign : Void (String)<br>
Assign : Void (Num)<br>
Assign : Void (Int)<br>
ToString : String{} () | 'override'<br>
CompareTo : Int{} (Object) | IComparable<br>
Equals : Bool{} (String) | IComparable<br>
ToString : String{} (String, IFormatProvider) | IEquatable<br>
```
-----------------------------------------------------------------
Examples:
```
Text mytext;
myText = new Text("Content!!!!!");
myText.Assign("reAssign!");
Num mytemporalnum;
mytemporalnum.Assign(1);
myText.Assign(mytemporalnum);
Text mtt;
mtt.Assign("reassign");
myText.Assign(mtt);
myText.Assign(123);
myText.ToString();
myText.CompareTo(mtt); //returns 0
myText.Equals(mtt); //Returns false
myText.ToString("format", new IFormatProvider());
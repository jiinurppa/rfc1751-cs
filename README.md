# Single file C# implementation of RFC1751

Encode a sequence of 8 bytes into 6 English words or decode 6 English words to 8 bytes.


[RFC memo: A Convention for Human-Readable 128-bit Keys](https://www.rfc-editor.org/rfc/rfc1751)

[Reference used (Python)](https://github.com/remram44/python-rfc1751/)

# Usage
```csharp
var testData = new byte[]{ 0xCC, 0xAC, 0x2A, 0xED, 0x59, 0x10, 0x56, 0xBE };
var result = RFC1751.BytesToString(testData);
Console.WriteLine(result); // Outputs: RASH BUSH MILK LOOK BAD BRIM
var bytes = RFC1751.StringToBytes(result);
Console.WriteLine(bytes.SequenceEqual(testData)); // Outputs: True
```

Here is the tree for calling Write or WriteLn in Lape. (Where "..." is any number parameters of any type)

```pascal
WriteLn(...);
  Write(...);
    for each param:
      _write(param); (overridable)
  _writeln(); (overridable)
```

Simba overrides _write and _writeln to handle adding the text to the debug memo. You can see the code [here](https://github.com/MerlijnWajer/Simba/blob/cf897367f37fe16137e6ff6942b321ecdf2b92b5/Units/MMLAddon/mmlpsthread.pas#L1288).
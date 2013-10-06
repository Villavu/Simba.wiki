Write and WriteLn are both Magic methods.

for each parameter you pass them they call ```_write(ToString(param));```.

Then WriteLn will call ```_writeln();```

Both ```_write``` and ```_writeln``` are overridable.

Simba overrides _write and _writeln to handle adding the text to the debug memo. You can see the code [here](https://github.com/MerlijnWajer/Simba/blob/cf897367f37fe16137e6ff6942b321ecdf2b92b5/Units/MMLAddon/mmlpsthread.pas#L1288).
It isn't possible to use a binary package of emacs from OSX 10.10 to versions bellow, due missing symbol `faccessat`. This symbol is only available in that version:

```
$ find . -name \*.h | xargs grep faccessat
./sys/syscall.h:#define	SYS_faccessat      466
./sys/unistd.h:int	faccessat(int, const char *, int, int) __OSX_AVAILABLE_STARTING(__MAC_10_10, __IPHONE_8_0);
```

Although Rudix builds Emacs with `-mmacosx-version-min=10.7` on OSX 10.10, it's using this symbol.

The whole error message on OS X 10.7:
```
$ /usr/local/bin/emacs
dyld: lazy symbol binding failed: Symbol not found: _faccessat
  Referenced from: /usr/local/bin/emacs
  Expected in: /usr/lib/libSystem.B.dylib

dyld: Symbol not found: _faccessat
  Referenced from: /usr/local/bin/emacs
  Expected in: /usr/lib/libSystem.B.dylib

Fatal error 5: Trace/BPT trap
Backtrace:
0   emacs                               0x000000010009d6a1 emacs_backtrace + 87
1   emacs                               0x0000000100083b4e terminate_due_to_signal + 97
2   emacs                               0x000000010009e0b1 system_process_attributes + 30
3   emacs                               0x000000010009d54a init_signals + 569
4   libsystem_c.dylib                   0x00007fff90786cfa _sigtramp + 26
5   libsystem_c.dylib                   0x00007fff9072ec25 _sread + 19
6   ???                                 0x00007fff6bcab948 0x0 + 140735001835848
7   libdyld.dylib                       0x00007fff975f4716 dyld_stub_binder_ + 13
8   emacs                               0x0000000100188168 syntax_code_spec + 224680
9   emacs                               0x000000010008481d main + 2669
10  emacs                               0x0000000100001f10 start + 52
Trace/BPT trap: 5
vm-lion:~ ruda$ emacs
vm-lion:~ ruda$ /usr/local/bin/emacs
dyld: lazy symbol binding failed: Symbol not found: _faccessat
  Referenced from: /usr/local/bin/emacs
  Expected in: /usr/lib/libSystem.B.dylib

dyld: Symbol not found: _faccessat
  Referenced from: /usr/local/bin/emacs
  Expected in: /usr/lib/libSystem.B.dylib

Fatal error 5: Trace/BPT trap
Backtrace:
0   emacs                               0x000000010009d6a1 emacs_backtrace + 87
1   emacs                               0x0000000100083b4e terminate_due_to_signal + 97
2   emacs                               0x000000010009e0b1 system_process_attributes + 30
3   emacs                               0x000000010009d54a init_signals + 569
4   libsystem_c.dylib                   0x00007fff90786cfa _sigtramp + 26
5   libsystem_c.dylib                   0x00007fff9072ec25 _sread + 19
6   ???                                 0x00007fff6071a948 0x0 + 140734811449672
7   libdyld.dylib                       0x00007fff975f4716 dyld_stub_binder_ + 13
8   emacs                               0x0000000100188168 syntax_code_spec + 224680
9   emacs                               0x000000010008481d main + 2669
10  emacs                               0x0000000100001f10 start + 52
Trace/BPT trap: 5
```
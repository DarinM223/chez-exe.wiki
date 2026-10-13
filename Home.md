Welcome to the chez-exe wiki!

To build `compile-chez-program` where the Chez Scheme installation directory is in `/usr/lib/csv10.4.1/`:

```
scheme --script gen-config.ss --prefix /usr/local/ --bindir /usr/local/bin   --libdir /usr/local/lib --bootpath /usr/lib/csv10.4.1/ta6le
```

To compile `game.ss` where the `compile-chez-program` executable is in `../../cloned/chez-exe/`:

```
../../cloned/chez-exe/compile-chez-program --chez-lib-dir ../../cloned/chez-exe game.ss
```
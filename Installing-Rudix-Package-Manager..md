# Alternative methods to install Rudix Package Manager.

## easy_install

Using Python's `easy_install` tool:

If you want to install to the system, the `rudix` utility will be available in `/usr/local/bin/rudix`. 
```bash
sudo easy_install rudix
```

If you want to install for the user, the `rudix` utility will be available in `~/Library/Python/2.7/bin/rudix` or `Python/2.6` for Snow Leopard.
```bash
easy_install --user rudix
```

## pip

If you already have `pip` installed:

And if you want to install to the system, the `rudix` utility will be available in `/usr/local/bin/rudix`.
```bash
sudo pip install rudix
```

And if you want to install for the user, the `rudix` utility will be available in `~/Library/Python/2.7/bin/rudix` or `Python/2.6` for Snow Leopard.

```bash
pip install --user rudix
```
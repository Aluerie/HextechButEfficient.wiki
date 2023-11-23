Welcome to the HextechButEfficient wiki!

## 🧑‍💻 Development note

I use 
```ps1
auto-py-to-exe
```

to convert my code into `.exe` file. 

* choose `__main__.py`
* Choose Window-based
* choose `One Directory`
* choose the icon
* Extra files -> Folder -> Assets -> put in root
* Advanced -> name: HextechButEfficient

or the command
```ps1
pyinstaller --noconfirm --onedir --windowed --icon "D:/LAPTOP/HextechButEfficient/assets/icons/sivir_icon.ico" --name "HextechButEfficient" --add-data "D:/LAPTOP/HextechButEfficient/assets;."  "D:/LAPTOP/HextechButEfficient/__main__.py"
```

After generating the output go there and copy-paste our `assets/` folder there since `auto-py-to-exe` doesn't add them properly into the root (or am I stupid?).

Now we can zip it and ship it.

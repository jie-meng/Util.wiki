# Classes #
### TextCfg ###

Read and write cfg file.

```
TextCfg text_cfg("./cfg");
unsigned short port = text_cfg.getValue<unsigned short>("App.Log.Port", 8001);
text_cfg.setValue("App.Log.Path", std::string("./"));
text_cfg.save();
```

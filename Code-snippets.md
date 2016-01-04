```
from dfwinreg import registry
from winreg_kb import collector

filename = 'NTUSER.DAT'
Key_path = 'HKEY_LOCAL_MACHINE\\Software\\Microsoft\\Windows\\CurrentVersion'

collector_object = collector.WindowsVolumeCollector()
collector_object.GetWindowsVolumePathSpec(filename)

registry_file_reader = collector.CollectorRegistryFileReader(collector_object)
win_registry = registry.WinRegistry(registry_file_reader=registry_file_reader)

registry_key = self._registry.GetKeyByPath(key_path)
```
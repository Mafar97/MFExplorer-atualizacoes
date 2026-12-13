## MFExplorer 1.0.9

- O achador de duplicados agora **pula as pastas do sistema e de programas** por padrão: Windows, Arquivos de Programas, ProgramData, AppData, node_modules, site-packages e parecidas. Nelas as cópias são de propósito (por exemplo clang.exe e clang++.exe do Python) e apagar pode quebrar programas.
- Se quiser procurar nelas mesmo assim, desligue a opção "Ignorar pastas do sistema e de programas" na página de Duplicados.

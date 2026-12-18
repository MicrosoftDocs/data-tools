---
title: Release History for SQL Server Management Studio
description: Learn about the release history for SQL Server Management Studio (SSMS).
author: mbarickman
ms.author: mbarickman
ms.reviewer: mahyon
ms.date: 12/16/2026
ms.service: sql-server-management-studio
ms.topic: concept-article
ms.collection:
  - data-tools
---

# Release history for SQL Server Management Studio

SQL Server Management Studio is regularly updated to provide new features, performance and reliability improvements, security updates, and bug fixes.

[!INCLUDE [ssms-21-md](includes/ssms-21-md.md)] introduces Preview and Release channels to give you the flexibility and control to decide when to adopt feature updates. The latest release on each channel is always the most secure version, so you should stay up to date regardless of the channel you choose.

For more information, see:

- [SQL Server Management Studio (SSMS) support policy](support-policy.md)
- [Channels for SQL Server Management Studio](install/channels-release.md)

## Release notes

Here are the release notes for different versions of SQL Server Management Studio:

- [SQL Server Management Studio 22 release notes](release-notes-22.md)
- [SQL Server Management Studio 21 release notes](release-notes-21.md)
- [SQL Server Management Studio 20 release notes](release-notes-20.md)

## Update your installation to a specific release

If you need to install or update to a specific release of SSMS, you can find the available bootstrapper in the [Evergreen bootstrapper](#evergreen-bootstrapper) table.

## Uninstall SSMS to go back to an earlier release

<!--To install an earlier release of SQL Server Management Studio 22, uninstall your current installation. Then, use one of the links later in this article to reinstall the version that you want.

1. On Windows, open the Visual Studio Installer.
1. Uninstall all instances of SQL Server Management Studio 22 listed in the Visual Studio Installer.
1. From Programs and Features in the Control Panel, find **SQL Server Management Studio 22**, and uninstall it.-->

To install an earlier release of SQL Server Management Studio 21.x or earlier for a major version (for example, to downgrade from SSMS 21.6 to SSMS 20.2), uninstall your current installation. Then, use one of the links later in this article to reinstall the version that you want.

- On Windows, from **Programs and Features** in the Control Panel, find your version of **SSMS** and uninstall it.

Before attempting to install a previous version of SQL Server Management Studio, refer to the [support policy](support-policy.md). Microsoft doesn't guarantee support outside of this policy.

If a corrupted install prevents you from following the previous steps, follow the steps to remove SQL Server Management Studio with the [InstallCleanup.exe tool](install/uninstall.md#remove-all-with-installcleanupexe).

Uninstalling SSMS doesn't remove standalone products and components such as .NET and Visual C++ Redistributables. You might need to remove these components manually from **Apps and Features** in Windows Settings.

## Release dates and build numbers

This section provides links to the publicly released bootstrappers for SQL Server Management Studio. The bootstrappers initiate Visual Studio's installation process. Only the latest release is supported.

To verify what version a given bootstrapper installs, right-click on the bootstrapper `vs_SSMS.exe`, choose **Properties** > **Details**, and look at the Product Version information. The version number should always be read as *latest of that version*. A bootstrapper with a Product Version of 21.0 installs the latest 21.0.x servicing release that's available.

### Evergreen bootstrapper

The bootstrapper in the following table always installs the latest release of SSMS from its respective channel.

| Channel | Version | Bootstrapper |
| --- | --- | --- |
| Release | [!INCLUDE [latest-build](includes/latest-build.md)] | [SQL Server Management Studio GA](https://aka.ms/ssms/22/release/vs_SSMS.exe) |
| Release | 22.13.0 | [SQL Server Management Studio 22.13.0](https://download.microsoft.com/download/2643a165-110c-4c0e-b13e-b048f901027a/f6f7124b-816a-4e7c-8f67-58d957997f27/vs_SSMS.exe) |
| Release | 22.12.1 | [SQL Server Management Studio 22.12.1](https://download.visualstudio.microsoft.com/download/pr/646c5a89-4d3a-4f43-985e-9c4c6771f304/32a4354196367e2d983e925d84e0ce56c8932d2b037fdc118f95b10e758185c5/vs_SSMS.exe) |
| Release | 22.12.0 | [SQL Server Management Studio 22.12.0](https://download.visualstudio.microsoft.com/download/pr/4aa37a90-1dc9-4507-9e7b-49134341b6c4/43035bcdce0d43e35445782fb9a286830efe8cd660b9a8aacf90fa349065d8b8/vs_SSMS.exe) |
| Release | 22.11.3 | [SQL Server Management Studio 22.11.3](https://download.visualstudio.microsoft.com/download/pr/5f474104-723f-4007-bf4c-92e42a23dcc6/8784f511aa380e8637ce005bbecb81a6a071140465f33e7114deebd0caebf876/vs_SSMS.exe) |
| Release | 22.11.2 | [SQL Server Management Studio 22.11.2](https://download.visualstudio.microsoft.com/download/pr/9a3f23c2-cc94-49a0-88c0-f9f19f2ac9df/55e97b2746e1a73a34c38e29d2e8170dc825eb836b879e7d676ab223515396d3/vs_SSMS.exe) |
| Release | 22.11.1 | [SQL Server Management Studio 22.11.1](https://download.visualstudio.microsoft.com/download/pr/e07fb79d-d4ec-45bc-b19d-200bc819ee8d/bf9e70ba695a1aa4d6b991bd623541a2b8ce3fac3c17fe430291bc60c7692f59/vs_SSMS.exe) |
| Release | 22.11.0 | [SQL Server Management Studio 22.11.0](https://download.visualstudio.microsoft.com/download/pr/4ee8a2e7-bc71-435a-8180-6703ab4d2017/dce5733b30d9048220fe35d92ef6a5101cdcde37aae738537b82c687645710fe/vs_SSMS.exe) |
| Release | 22.10.2 | [SQL Server Management Studio 22.10.2](https://download.visualstudio.microsoft.com/download/pr/daabba86-451d-47eb-aae2-c96c177f6868/e7b3885d3a0febb83b7a5cb155efd8410a9a651a1be16eaaa35d594c4d1d75d2/vs_SSMS.exe) |
| Release | 22.10.1 | [SQL Server Management Studio 22.10.1](https://download.visualstudio.microsoft.com/download/pr/7437128c-6580-48ab-9c69-f7452be2ee7f/f5f82e51c17586e223e15f9ecba0ceccaef83a07bf327a9b7511cecd6b7719cf/vs_SSMS.exe) |
| Release | 22.10.0 | [SQL Server Management Studio 22.10.0](https://download.visualstudio.microsoft.com/download/pr/af2bf19c-59e9-48c4-bac6-019f173389ac/1dab93450311bab4a759f4e85f76ebe749b261041b00fd24a6a2db5f21971a0a/vs_SSMS.exe) |
| Release | 22.9.2 | [SQL Server Management Studio 22.9.2](https://download.visualstudio.microsoft.com/download/pr/fe4fb3e6-ea32-4ae3-b154-72821a274f0d/3826637010859431029327f8cb8d63608166da459bd5ca3da5ad524c80892270/vs_SSMS.exe) |
| Release | 22.9.1 | [SQL Server Management Studio 22.9.1](https://download.visualstudio.microsoft.com/download/pr/7834fc97-5a8c-4392-a2a9-ed4b98f77180/afe9a072e7c230f87e639cfd10868b37804152ee91997f0e72c49282686b70fe/vs_SSMS.exe) |
| Release | 22.9.0 | [SQL Server Management Studio 22.9.0](https://download.visualstudio.microsoft.com/download/pr/b1ea2f6c-5e55-49bc-81e8-7623cc5a6743/3a464c9f251ad95716f197e1c76d0ecd4e96dbdf4b22ef8709a83602ff3b5eb4/vs_SSMS.exe) |
| Release | 22.8.2 | [SQL Server Management Studio 22.8.2](https://download.visualstudio.microsoft.com/download/pr/58aec969-7d60-47ab-a001-285ca0c69097/48e041e0c0733e22d9035a085cfea82370c9ca1dc0dcc8f8d2717453f8b5e35f/vs_SSMS.exe) |
| Release | 22.8.1 | [SQL Server Management Studio 22.8.1](https://download.visualstudio.microsoft.com/download/pr/2d2982b2-bb55-4ed1-981b-9c3fc7bf3b12/9146a054df61eb63593dd557359b4397eade954c07d1c56ff874884b46563a97/vs_SSMS.exe) |
| Release | 22.8.0 | [SQL Server Management Studio 22.8.0](https://download.visualstudio.microsoft.com/download/pr/e05c0bc8-d058-4b2b-937c-1c80073d7633/059d84ec668e6cb82f7471852cca2daacfc156c8a77136e9f45222ba80948580/vs_SSMS.exe) |
| Release | 22.7.2 | [SQL Server Management Studio 22.7.2](https://download.visualstudio.microsoft.com/download/pr/4c1645e2-fb0d-4889-a6b9-3fb6fd3a782f/398cc5c7919bf1be33b9bfb876831f2bd324d376136a902912b1fe45998ff3ca/vs_SSMS.exe) |
| Release | 22.7.1 | [SQL Server Management Studio 22.7.1](https://download.visualstudio.microsoft.com/download/pr/a95b7880-2074-4c46-bdbf-e1b8c547ac60/bc34d75d5b325e2cc9c804019442a7ef2599ab33eda2011a9aec23745239d048/vs_SSMS.exe) |
| Release | 22.7.0 | [SQL Server Management Studio 22.7.0](https://download.visualstudio.microsoft.com/download/pr/105ab965-3bff-41cb-a75d-b4020a784328/1b424980a39e6408fec3a24977c6f0aa69bdac9bbf937cef2eadbcce86bb17e9/vs_SSMS.exe) |
| Release | 22.6.0 | [SQL Server Management Studio 22.6.0](https://download.visualstudio.microsoft.com/download/pr/c40d2503-2e56-4f54-96c2-d886056cfedb/7b7e3d2c029a74af8ba86a2e6fe1cdabecb39732ad041f6d25d15bf89f2913a4/vs_SSMS.exe) |
| Release | 22.5.2 | [SQL Server Management Studio 22.5.2](https://download.visualstudio.microsoft.com/download/pr/ef8a1da5-1f31-4995-8be6-cb9800f90516/48044f0377d8387a50442c6d7093d3b2a55735b2b1ff0b680c452a64fada2636/vs_SSMS.exe) |
| Release | 22.5.0 | [SQL Server Management Studio 22.5.0](https://download.visualstudio.microsoft.com/download/pr/7b660e19-415f-4c6c-bc8a-6a0b524cc688/1f9caf4ef28bf1a7ca10c4a21aeb5413b56aad3f6c7ecfc5fa0900a7037b6843/vs_SSMS.exe) |
| Release | 22.4.1 | [SQL Server Management Studio 22.4.1](https://download.visualstudio.microsoft.com/download/pr/691c58af-be53-40df-9b3e-d4fb7c24879f/fa33ed7913b30e6c73f160e9f71445e2f51e4f63f9555cba44e8f25b610aa204/vs_SSMS.exe) |
| Release | 22.3.3 | [SQL Server Management Studio 22.3.3](https://download.visualstudio.microsoft.com/download/pr/c7f9c40d-5956-4fa0-bd04-b866c2461198/58efa2590bf79fcea84f35cb6d0c5f6b852f7aa21a8e40939d1fdfe9cba80650/vs_SSMS.exe) |
| Release | 22.3.2 | [SQL Server Management Studio 22.3.2](https://download.visualstudio.microsoft.com/download/pr/2b23517b-e100-42e1-a560-063af6edc4ec/e4418cafa3c1ab535f0f26ac97184749d5ccaa71349d6d174b203e591c21ee0b/vs_SSMS.exe) |
| Release | 22.3.0 | [SQL Server Management Studio 22.3.0](https://download.visualstudio.microsoft.com/download/pr/50e56d52-cb9f-4891-880e-59ab5de5c80d/adeb6cf1c1f9b6c472b870eee7a4883efd1636c3a5457a7b36c69f2b1fd56e37/vs_SSMS.exe) |
| Release | 22.2.1 | [SQL Server Management Studio 22.2.1](https://download.visualstudio.microsoft.com/download/pr/98009c04-e4b8-4223-8794-58f961de75a4/75159abce36103c35f173e03b7b3ec0b004094013968f5980d77a4c0436e36c7/vs_SSMS.exe) |
| Release | 22.1 | [SQL Server Management Studio 22.1](https://download.visualstudio.microsoft.com/download/pr/451b234a-4e25-491d-a007-bf3e55b2562f/4a7eda53a20fecf4d012d8b845bf4b7e2c94a4bced41f979b85cdee1b517021f/vs_SSMS.exe) |
| Release | 22.0 | [SQL Server Management Studio 22.0](https://download.visualstudio.microsoft.com/download/pr/d3b4e0f6-4bc0-4ec0-ba9c-20b355d61cc4/b50e52759454345ab17bdafcb40774f9bc635cf8fd933dacc4097909f3dbccf7/vs_SSMS.exe) |

### Fixed version installers

This table lists latest build numbers of publicly released versions of SQL Server Management Studio, the release date, and download link.

| SSMS version | Build number | Release date |
| --- | --- | --- |
| [21.6.17](https://download.visualstudio.microsoft.com/download/pr/5967a899-96aa-47e2-a7c5-1b7192f292ee/cb58e449b5f554b28fa66a2a04d7c1bf55073f16242c8eb3b4d63fbfc10de5d0/vs_SSMS.exe) | 21.6.17 | October 14, 2025 |
| [20.2.1](https://go.microsoft.com/fwlink/?linkid=2313753&clcid=0x409) | 20.2.37.0 | April 8, 2025 |
| [19.3](https://go.microsoft.com/fwlink/?linkid=2257624&clcid=0x409) | 19.3.4.0 | January 10, 2024 |
| [18.12.1](https://go.microsoft.com/fwlink/?linkid=2199013&clcid=0x409) | 15.0.18420.0 | June 21, 2022 |
| [17.9.1](https://go.microsoft.com/fwlink/?linkid=2043154&clcid=0x409) | 14.0.17289.0 | November 21, 2018 |
| [16.5.3](https://go.microsoft.com/fwlink/?LinkID=840946) | 13.0.16106.4 | January 30, 2017 |

## Related content

- [Channels for SQL Server Management Studio](install/channels-release.md)
- [SQL Server Management Studio (SSMS) support policy](support-policy.md)

# Audio Extractor
The Audio Extractor tool helps **extract and name** the individual raw audio files for SkySaga.

# Prerequisites
 - .NET 8
 - Visual Studio 17.8 or later

# Extraction Guide
1. Compile the `AudioExtractor.sln` project with Visual Studio.
2. Copy the `WWiseCatalogue.json` and `AudioExtrator.exe` to the `.\Client\Data\Audio\` folder.
> Note: The `WWiseCatalogue.json` needs to be from the correct [client version](Client-Versions).
3. Run the tool and it will extract and name all the individual raw audio files to the `.\Extracted\` folder.

# Conversion Guide (Optional)
1. Download the latest release of [vgmstream](https://github.com/vgmstream/vgmstream/releases).
2. Run the following command `vgmstream-cli.exe file_name.wem -o file_name.wav` for each `.wem` file in the `.\Extracted\` folder.
> Note: If you're using Windows you can create a `.bat` file with the below and drag and drop the `Extracted` folder instead.
> ```bash
> for /r %1 %%i in (*.wem) do X:\vgmstream\vgmstream-cli.exe "%%i" -o "%%~dpni.wav"
> ```
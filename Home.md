Welcome to the `Croher` wiki!

`Croher` is a compiler for [`Codes Run On Humans`](https://github.com/CodesRunOnHumans/CodesRunOnHumans.git).

## Downloading

`Croher` can be downloaded [here](https://github.com/CodesRunOnHumans/Croher/releases).

> `Croher` is built against dotnet 6 (or dotnet 5 for v1.0.0), so it can work on most operate systems where the runtime have been installed.
> You can download the runtime [here](https://dotnet.microsoft.com/download/dotnet).

## Quick Start

1. Unzip the downloaded zip file, which includes the compiler `Croher.dll` with its config `Croher.runtimeconfig.json` and an example `Croh` code file `TestCodes.croh`.
2. Just try `dotnet Croher.dll build -in TestCodes.croh -out output.txt` and you will know how it works.
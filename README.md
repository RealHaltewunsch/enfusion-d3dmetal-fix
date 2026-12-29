# Arma Reforger on Mac with CrossOver (D3DMetal)

A `dxgi.dll` graphics fix for Arma Reforger on Apple Silicon Macs. It addresses display adapter detection and stretched geometry. This fork also fixes a crash during graphics initialization with D3DMetal from Game Porting Toolkit 4.0 beta 4. The stretched-geometry fix may be unavailable on that beta.

## Requirements

- An Apple Silicon Mac with CrossOver and D3DMetal enabled for the bottle.
- Windows Steam and Arma Reforger installed in that bottle.
- Tested with D3DMetal 3.0 and 4.0 beta 4.

## Install and run

1. Build the DLL from this fork:

   ```sh
   brew install mingw-w64
   ./build.sh
   ```

2. Copy `dist/dxgi.dll` into `steamapps/common/Arma Reforger/`, next to `ArmaReforgerSteam.exe`.
3. For a bottle in the default CrossOver location, run the included launcher with your bottle name:

   ```sh
   BOTTLE="Steam" ./run-reforger.sh
   ```

   Add `-window` for windowed mode. If you use your own launcher, set the `dxgi` override to **Native, then Builtin**.

Steam’s **Play** button uses the BattlEye launcher, which fails in CrossOver. The included script starts the game directly. Use it for single-player and servers that allow connections without BattlEye.

## License

[Apache License 2.0](LICENSE). Forked from [BlenderRUS/enfusion-d3dmetal-fix](https://github.com/BlenderRUS/enfusion-d3dmetal-fix), based on [vec715/enfusion-dxgi-fix](https://github.com/vec715/enfusion-dxgi-fix). Include `LICENSE` and `NOTICE` when redistributing.

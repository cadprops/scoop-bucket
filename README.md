# CADProps Scoop bucket

[Scoop](https://scoop.sh/) manifests for [CADProps Viewer](https://www.cadprops.com/desktop/), an offline Windows CAD viewer that opens SolidWorks (SLDPRT, SLDASM), CATIA (CATPart, CATProduct), Siemens NX PRT, Creo PRT, Inventor (IPT, IAM), Solid Edge, STEP AP203/AP214/AP242, IGES, STL, DXF and G-code files and measures the B-Rep geometry without the CAD program that created the file.

## Install

```powershell
scoop bucket add cadprops https://github.com/cadprops/scoop-bucket
scoop install cadprops/cadprops-viewer
```

## Update

```powershell
scoop update
scoop update cadprops-viewer
```

## Uninstall

```powershell
scoop uninstall cadprops-viewer
```

## Notes

- The installer is an Inno Setup package and is installed silently into the Scoop app directory.
- Windows 10/11 x64 and the Microsoft Edge WebView2 runtime are required. Scoop does not install WebView2 automatically; if it is missing, get it from <https://developer.microsoft.com/microsoft-edge/webview2/> or install the `extras/webview2` manifest.
- The free tier covers STEP, IGES, STL, DXF and G-code. Pro adds native CAD formats, measurement, 3D comparison, sheet metal unfold and export; see <https://www.cadprops.com/desktop/>.
- `checkver` is not configured because the product page does not expose the installer file name in static HTML. Manifests are updated by hand with each release.

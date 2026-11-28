## Opening the download

These builds are not code-signed, so Windows and macOS warn the first time
you open them. That is expected.

* **Windows:** unzip and run `RetirementTaxPlannerLite.exe`. If SmartScreen
  says "Windows protected your PC", click **More info**, then **Run anyway**.
  To skip the warning, right-click the zip *before* unzipping it, choose
  **Properties**, tick **Unblock**, and click **OK**.
* **macOS** (Apple Silicon): unzip, drag the app to Applications, and open
  it. When macOS says it can't check the app, click **Done**, go to
  **System Settings > Privacy & Security**, scroll down, click
  **Open Anyway**, and confirm. You do this once per version. If macOS
  instead says the app "is damaged", open Terminal and run
  `xattr -cr /Applications/RetirementTaxPlannerLite.app`, then open it again.
* **Linux** (x86-64): unzip and run
  `RetirementTaxPlannerLite/RetirementTaxPlannerLite`.

## Checking the download

`SHA256SUMS.txt` lists a SHA-256 checksum for each zip. Each zip also has a
GitHub build attestation showing it was built from this repository by its
*build apps* workflow. See *Checking a download* in
[docs/packaging.md](https://github.com/Terncoil/RetirementTaxPlannerLite/blob/main/docs/packaging.md#checking-a-download).

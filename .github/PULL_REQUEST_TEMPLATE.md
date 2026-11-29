## Summary

- **Target Device / SoC**:
- **Target Subsystem**:
- **Verification**:

## Device / Silicon PR Checklist

- [ ] **DCO 1.1 Signed-off**: Every commit includes a valid `Signed-off-by:` trailer (`git commit -s`).
- [ ] **Zero Proprietary Blobs**: Zero `.so`, `.ko`, `.img`, `.erofs`, `.hap`, `.apk`, `.ta`, `.bin`, `.fw`, `.dtb`, `.dtbo`, `.ttf`, `.otf`, or `.sdf` files.
- [ ] **Zero Device PII & Trademark Hygiene**: Zero SN/IMEI/MAC, zero private keys, zero workstation `/home/<user>` paths, zero unauthorized third-party brand trademarks.
- [ ] **Zero Duplication**: Shared cross-silicon code lives in `UniOHOS/core` / `UniOHOS/builder`, not copied here.
- [ ] **Critical Partition Safety**: Modem and hardware calibration partitions remain strictly `ro,norecovery`.

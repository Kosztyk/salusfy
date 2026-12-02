# HACS publishing for Salus Cloud Native

Salus Cloud Native is in the default HACS catalog. Users can search for **Salus Cloud Native** in HACS to install the integration. The catalog entry uses `salus_cloud_native` and installs to `custom_components/salus_cloud_native/`. [Merged catalog submission](https://github.com/hacs/default/pull/12460)

The v1.2.5 patch updates both climate zones for the Home Assistant 2026.11 temperature API. Installations still using the pre-v1.2.4 `salus` domain need a manual migration. [v1.2.5 release](https://github.com/Kosztyk/salusfy/releases/tag/v1.2.5) · [Migration instructions](README.md#existing-salus-installations--required-manual-migration)

## Real-device testing evidence

**RT310i operation with the supplied v1.2.2 build was successfully confirmed by a real device owner** in [issue #8](https://github.com/Kosztyk/salusfy/issues/8#issuecomment-6474946410): “Wow, thank you for the fast answer. Works perfect.” The README, changelog, audit and validation notes now link this evidence explicitly.

**SALUS iT500, firmware 11.7:** repository maintainer and device owner `Kosztyk` confirmed successful real-device testing of **all implemented controls**, including zone-one and zone-two setpoints, operating modes and scheduled overrides, plus hot-water mode and boost. This confirmation was recorded on November 2, 2026. The [iT500 owner test report](VALIDATION.md#successful-real-device-test-it500) records successful `A85/A88/A89/A92`, `B85/B88/B89/B92`, `C42` and `C43` controls, including the paths specifically raised by the reviewer.

The documentation now records both real-device reports separately from static APK analysis and offline tests. No raw iT500 write trace has been supplied; the hardware evidence is an owner confirmation, not a published command capture. See [source provenance](SOURCE_PROVENANCE.md) for the original fork and MIT-client licensing scope. Reviewers can assess the linked confirmations for the retained controls. These reports do not claim universal coverage of other models/firmware; any newly added write path needs its own confirmation.

## Publishing a release

1. Set the version in the integration manifest, release workflow and repository packaging checks. Update the changelog and create the matching release notes file.
2. Run the tests and packaging checks, then merge the changes into `main`. [Validation commands](VALIDATION.md)
3. Check that the **HACS Validation**, **Hassfest Validation**, and **Packaging and Python checks** jobs all passed on the release commit. [Validation runs](https://github.com/Kosztyk/salusfy/actions/workflows/validate.yml)
4. The publication workflow tags the validated commit and creates the GitHub release when that commit is still the tip of `main`. Check the tag and release notes on the resulting release. [Publication runs](https://github.com/Kosztyk/salusfy/actions/workflows/release.yml)

# Salus Cloud Native v1.2.5

This patch fixes the three startup warnings about the deprecated climate temperature API on Home Assistant 2026.11 and later. Both thermostat zones now supply native Celsius readings and target setpoints. Home Assistant handles display units and converts setpoint commands to Celsius. The minimum supported Core version is 2025.8. [Issue #9](https://github.com/Kosztyk/salusfy/issues/9) · [Fix in PR #10](https://github.com/Kosztyk/salusfy/pull/10)

To upgrade from **v1.2.4**, update **Salus Cloud Native** in HACS and restart Home Assistant. Your existing integration entry and entities carry over. Users still on the legacy `salus` domain should follow the [domain migration guide](https://github.com/Kosztyk/salusfy/blob/v1.2.5/HOW_TO_MANUAL_INSTALL.md#3-existing-salus-to-salus_cloud_native-migration).

All 95 offline tests passed. Tests using Home Assistant Core 2025.8.0, 2026.10.2, 2026.11.2, 2026.11.3 and 2026.12.0 verified readings for both zones and Celsius/Fahrenheit conversion with a simulated SALUS connection. A 68 °F command produced a 20 °C setpoint in the selected zone. [Validation details](https://github.com/Kosztyk/salusfy/blob/v1.2.5/VALIDATION.md#v125-climate-temperature-tests)

# Zabbix Template — Generator (Emko Controller)

Monitoring template for diesel-generator controllers built on the
**Emko Elektronik OEM platform**
(vendor enterprise OID `.1.3.6.1.4.1.44646.71.20`).

Captures **all 68 controller parameters** under
`.1.3.6.1.4.1.44646.71.20.1.X.0` plus standard SNMP system items and
ICMP availability.

| Metric          | Value |
|-----------------|------:|
| Items           |    75 |
| Triggers        |    28 |
| Zabbix version  |   7.4 |

---

## Files

| File                                  | Purpose                                 |
|---------------------------------------|-----------------------------------------|
| `zabbix_template_generator.yaml`      | The importable template                 |
| `build_generator_template.py`         | Python generator that produces the YAML |

---

## Import

1. **Configuration → Templates → Import** in the Zabbix UI.
2. Select `zabbix_template_generator.yaml`.
3. Create a host with an **SNMPv2 interface** on port 161.
4. Link the **`Generator Emko`** template.
5. Set `{$SNMP_COMMUNITY}` to your actual community string.

---

## Macros

| Macro                | Default  | Notes                                       |
|----------------------|----------|---------------------------------------------|
| `{$SNMP_COMMUNITY}`  | `public` | **Set on host** to the actual community     |

---

## What is monitored

* Three-phase line voltages (L1-L2 / L2-L3 / L3-L1)
* Three-phase phase voltages (L1-N / L2-N / L3-N)
* Three-phase currents and powers (active per phase + total active /
  reactive / apparent / power factor)
* Engine RPM, load, status code, running time
* Mains-side voltages (for ATS / AMF supervision)
* Battery voltage and charging current
* Coolant / engine temperature, oil pressure, fuel level
* Last-alarm text, controller mode, configuration profile
* 13 boolean status flags (vendor-specific contacts — rename per site)
* `system.snmp.{name,contact,location,uptime}`
* ICMP ping / loss / response time

---

## Triggers (28)

All triggers use **proper hysteresis** (recovery threshold differs from
the firing threshold). Low-side alarms are gated on the engine actually
running (`RPM > 100`) so they never fire on a powered-off generator.

* **Battery:** low voltage `<11 V`, high voltage `>16.5 V`
* **Engine RPM:** too low `<1260` (gated on running), too high `>1800`
* **Engine temperature:** high `>100 °C`, **critical `>110 °C` (DISASTER)**
* **Output frequency:** low `<48 Hz` and high `>52 Hz` (gated on running)
* **Fuel cascade:** `<70 %` INFO, `<40 %` WARNING, `<20 %` HIGH
* **Oil pressure:** low `<3 bar` while running (HIGH)
* Six L-L voltage triggers (low gated on running, high always armed)
* Six L-N voltage triggers (low gated on running, high always armed)
* Three high-current triggers per phase (`>250 A`)
* **ICMP unreachable** for 5 minutes (HIGH)

---

## Rebuild from source

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pysnmp PyYAML

python build_generator_template.py
```

`zabbix_template_generator.yaml` is regenerated deterministically.
UUIDs are derived from a namespace + key path so re-imports update
existing items rather than creating duplicates.

---

## Compatibility

* Zabbix **7.4** (export `version: '7.4'`).
* SNMP polling uses `SNMP_AGENT` items only (no traps required).

## License

MIT.

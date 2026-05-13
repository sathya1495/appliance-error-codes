# Appliance Error Code Database

A free, open-source database of **97 appliance error codes** for Samsung, LG, Whirlpool, Bosch, and GE — machine-readable JSON format.

## What's Included

| File | Codes | Coverage |
|------|-------|----------|
| `codes/bosch-dishwasher.json` | 11 codes | Bosch Dishwasher |
| `codes/lg-dishwasher.json` | 10 codes | LG Dishwasher |
| `codes/lg-dryer.json` | 3 codes | LG Dryer |
| `codes/lg-washing-machine.json` | 11 codes | LG Washing Machine |
| `codes/samsung-dishwasher.json` | 14 codes | Samsung Dishwasher |
| `codes/samsung-dryer.json` | 13 codes | Samsung Dryer |
| `codes/samsung-washing-machine.json` | 18 codes | Samsung Washing Machine |
| `codes/whirlpool-dishwasher.json` | 8 codes | Whirlpool Dishwasher |
| `codes/whirlpool-washing-machine.json` | 9 codes | Whirlpool Washing Machine |

## Data Format

```json
{
  "code": "HE",
  "brand": "Samsung",
  "appliance": "Dishwasher",
  "meaning": "Heater circuit error — water not reaching target temperature",
  "difficulty": "Medium",
  "time_estimate": "30-60 minutes",
  "common_causes": ["Reset the Dishwasher", "Check the Heating Element", "Test the Thermistor"],
  "guide_url": "https://fixcodepro.com/samsung/dishwasher/error-he/"
}
```

## Interactive Diagnostic Guides

Every code in this database has a corresponding **interactive troubleshooting guide** with:
- Step-by-step diagnostic flowcharts (unique SVG decision trees)
- Real part numbers and tool requirements
- DIY vs professional cost estimates
- "Did this fix work?" community voting

👉 **[FixCodePro.com](https://fixcodepro.com)** — Free appliance error code guides with diagnostic flowcharts.

## Use Cases

- Build appliance repair apps
- Power chatbots that help users troubleshoot
- Academic research on appliance reliability
- Data analysis on common failure modes

## Contributing

PRs welcome! If you have error codes for brands not yet covered, submit a PR following the JSON format above.

## License

MIT — use this data however you like. Attribution appreciated but not required.

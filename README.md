# Harvest Yield Estimator - Africa

Accurate harvest yield predictions for African farmers to plan logistics, storage, labor, and market sales.

**Live Demo**: [Your Demo URL]

## Quick Start

```bash
# Clone and run
git clone https://github.com/yourusername/harvest-estimator-africa.git
cd harvest-estimator-africa
open harvest-estimator.html
```

No installation, no dependencies. Just open and estimate.

## Features

- ✅ **16 major African crops** with region-specific yield data
- ✅ **Smart yield calculations** based on farming conditions
- ✅ **Logistics planning** (transport, storage, labor needs)
- ✅ **Financial estimates** with local currency support
- ✅ **Comparison tables** showing yield scenarios
- ✅ **Personalized recommendations** to improve yields
- ✅ **100% offline** functionality
- ✅ **Mobile-responsive** design

## Why This Matters for African Farmers

**The Problem:**
- **40% post-harvest losses** due to poor planning
- Farmers can't arrange transport without knowing harvest size
- Storage facilities are under or over-booked
- Labor shortages during harvest because needs aren't predicted
- Markets are flooded because everyone harvests at once

**The Solution:**
- Plan transport weeks in advance
- Book appropriate storage space
- Hire labor early
- Negotiate better prices with buyers (know your quantities)
- Reduce post-harvest losses

## Supported Crops

### Cereals
- 🌽 **Maize/Corn** - 2,500 kg/ha avg
- 🌾 **Rice** - 3,000 kg/ha avg
- 🌾 **Wheat** - 2,000 kg/ha avg
- 🌾 **Sorghum** - 1,800 kg/ha avg
- 🌾 **Millet** - 1,500 kg/ha avg

### Legumes
- 🫘 **Beans** - 1,200 kg/ha avg
- 🥜 **Groundnuts** - 1,400 kg/ha avg

### Tubers
- 🍠 **Cassava** - 12,000 kg/ha avg
- 🍠 **Sweet Potato** - 8,000 kg/ha avg
- 🥔 **Irish Potatoes** - 15,000 kg/ha avg

### Vegetables
- 🍅 **Tomatoes** - 25,000 kg/ha avg
- 🧅 **Onions** - 18,000 kg/ha avg
- 🥬 **Cabbage** - 30,000 kg/ha avg

### Cash Crops
- ☕ **Coffee** - 800 kg/ha avg
- 🍵 **Tea** - 2,000 kg/ha avg
- 🎋 **Sugarcane** - 60,000 kg/ha avg

*All yields are for average conditions. Calculator adjusts based on your inputs.*

## How It Works

### Yield Calculation Formula

```javascript
Actual Yield = Base Yield × Irrigation Factor × Soil Factor × Fertilizer Factor

Example for Maize:
Base Yield = 2,500 kg/ha
Irrigated = 1.5x
Good Soil = 1.3x
Recommended Fertilizer = 1.2x

Actual = 2,500 × 1.5 × 1.3 × 1.2 = 5,850 kg/ha
```

### Adjustment Factors

**Irrigation:**
- Rainfed: 1.0x (baseline)
- Mixed: 1.2x (some irrigation)
- Irrigated: 1.5x (full irrigation)

**Soil Quality:**
- Poor: 0.6x
- Average: 1.0x
- Good: 1.3x
- Excellent: 1.6x

**Fertilizer:**
- None: 0.7x
- Organic only: 0.9x
- Minimal chemical: 1.0x
- Recommended: 1.2x
- Intensive: 1.4x

## Logistics Calculations

### Transport Needs
```javascript
// Based on 2-ton pickup truck
transportTrips = totalYield / 2000
```

### Storage Space
```javascript
// 200kg per square meter
storageArea = totalYield / 200
```

### Labor Requirements
```javascript
// Crop-specific harvest days × farm size
laborDays = farmSize × harvestDaysPerHectare
```

## Regional Yield Data

### East Africa (Average kg/ha)
| Crop | Kenya | Tanzania | Uganda | Ethiopia |
|------|-------|----------|--------|----------|
| Maize | 1,800 | 1,600 | 2,200 | 2,500 |
| Beans | 800 | 900 | 1,100 | 1,200 |
| Coffee | 600 | 700 | 800 | 400 |

### West Africa
| Crop | Nigeria | Ghana | Mali | Burkina Faso |
|------|---------|-------|------|--------------|
| Rice | 2,500 | 2,800 | 2,000 | 1,800 |
| Cassava | 13,000 | 15,000 | 10,000 | 8,000 |
| Groundnut | 1,300 | 1,500 | 1,100 | 900 |

### Southern Africa
| Crop | South Africa | Zimbabwe | Zambia | Malawi |
|------|--------------|----------|--------|--------|
| Maize | 5,000 | 1,200 | 2,800 | 1,800 |
| Wheat | 3,500 | - | - | - |
| Tobacco | - | 2,000 | 2,200 | 1,800 |

## Sample Estimates

### Example 1: Smallholder Maize Farmer (Kenya)
**Inputs:**
- Farm size: 2 hectares
- Crop: Maize
- Rainfed
- Average soil
- Minimal fertilizer

**Results:**
- Yield: 2,500 kg/ha
- Total harvest: 5,000 kg
- Bags (90kg): 56 bags
- Transport: 3 trips
- Storage: 25 m²
- Labor: 6 person-days
- Estimated value: KES 150,000

### Example 2: Commercial Rice Farm (Nigeria)
**Inputs:**
- Farm size: 20 hectares
- Crop: Rice
- Irrigated
- Good soil
- Recommended fertilizer

**Results:**
- Yield: 7,020 kg/ha
- Total harvest: 140,400 kg
- Bags: 1,560 bags
- Transport: 71 trips
- Storage: 702 m²
- Labor: 80 person-days
- Estimated value: NGN 6,318,000

### Example 3: Vegetable Farmer (Tanzania)
**Inputs:**
- Farm size: 0.5 hectares
- Crop: Tomatoes
- Mixed irrigation
- Excellent soil
- Intensive fertilizer

**Results:**
- Yield: 67,200 kg/ha
- Total harvest: 33,600 kg
- Transport: 17 trips
- Storage: 168 m²
- Labor: 5 person-days
- Value: TZS 1,344,000

## Customization

### Add New Crops

```javascript
const CROPS = [
    {
        id: 'your_crop',
        name: 'Your Crop Name',
        icon: '🌱',
        baseYield: 0000,      // kg per hectare
        price: 00,            // local currency per kg
        harvestDays: 0        // days of labor per hectare
    }
];
```

### Adjust Regional Factors

```javascript
// Country-specific yield adjustments
const REGIONAL_FACTORS = {
    KE: { maize: 0.9 },  // Kenya maize 10% below average
    NG: { rice: 1.1 }    // Nigeria rice 10% above average
};
```

## Best Practices for Accurate Estimates

### Do:
✅ Use realistic soil quality assessment
✅ Account for local rainfall patterns
✅ Consider your actual fertilizer application
✅ Update estimates if conditions change
✅ Add 10-20% buffer for uncertainties

### Don't:
❌ Overestimate yield to impress buyers
❌ Forget to account for pest/disease losses
❌ Use excellent conditions unless proven
❌ Plan transport for 100% of estimate (plan for 80-90%)

## Yield Improvement Tips

### Short-term (This Season)
1. **Proper spacing** - Follow recommended plant density
2. **Timely weeding** - First 6 weeks critical
3. **Pest management** - Scout fields weekly
4. **Right harvest time** - Don't harvest too early/late

### Medium-term (Next Season)
1. **Soil testing** - Know your NPK levels
2. **Quality seeds** - Use certified varieties
3. **Water management** - Install simple irrigation
4. **Crop rotation** - Break pest/disease cycles

### Long-term (Years)
1. **Soil improvement** - Compost, manure, cover crops
2. **Infrastructure** - Permanent irrigation systems
3. **Mechanization** - Appropriate tools for scale
4. **Knowledge** - Training on best practices

## Common Mistakes to Avoid

1. **Underestimating losses** - Plan for 10-15% field loss
2. **Wrong harvest timing** - Costs 20-30% yield
3. **Poor drying** - Leads to mold and rejection
4. **Inadequate storage** - Rats, moisture damage
5. **Late transport** - Spoilage in the field

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+
- Mobile browsers

## Contributing

1. Fork the repo
2. Add crop data for your region
3. Improve yield formulas with local research
4. Translate to local languages
5. Submit pull request

## Data Sources

Yield data compiled from:
- FAO Statistics (FAOSTAT)
- National Agricultural Statistics
- Research institutions (IITA, CIMMYT, ICRISAT)
- Extension services
- Farmer cooperatives

## Limitations

- **Averages**: Uses regional averages, not field-specific
- **Weather**: Can't predict droughts, floods, pests
- **Prices**: Market prices fluctuate
- **Variety**: Doesn't account for specific varieties

## License

MIT License - use freely, modify, distribute.

## Contact

- **Issues**: [GitHub Issues](https://github.com/yourusername/harvest-estimator-africa/issues)
- **Email**: your.email@example.com
- **Twitter**: [@yourhandle](https://twitter.com/yourhandle)

## Roadmap

**v1.1**
- [ ] More crops (50+ total)
- [ ] Weather integration
- [ ] Historical yield tracking
- [ ] Cooperative planning features
- [ ] Market price updates

**v2.0**
- [ ] Mobile app
- [ ] SMS-based version
- [ ] Multi-farm management
- [ ] Buyer connections
- [ ] Insurance integration

---

**Part of 90-Day Coding Challenge for African Development** | Day 36 of 90

Previous: [Day 35 - Plastic Usage Tracker](../day-35-plastic-tracker) | Next: [Day 37 - Science Experiment Simulator](../day-37-science-simulator)

---

**🌾 Better Planning = Less Waste = More Income**

Estimate accurately. Plan properly. Harvest successfully.
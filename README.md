> Read first: [READING_PROTOCOL.md](READING_PROTOCOL.md) (how to read this repo).
> Map, not prescription. Errors are data. Check it. Built for the need, revisable.

> Before reading or editing anything here, read READ_ME_THIS_WAY.md.
> Mismatches, dead ends and odd names in this repo are kept on purpose.
> Looking for a tool by what's going wrong?
> See TOOL_FINDER: https://github.com/JinnZ2/Simulators/blob/main/TOOL_FINDER/TOOL_FINDER.md

# Shadow Hunting Framework

## Exploring Geometric Patterns in Systems Science Calls “Inefficient”

**Author:** JinnZ2 and AI collaborators  
**License:** CC0-1.0  
**Status:** Active development, ready for testing

-----

## What This Is

Standard efficiency metrics may not capture the full picture. Some energy categorized as **waste** could involve **geometric patterns and coupling mechanisms** worth investigating.

This repository explores that hypothesis and gives you tools to:

1. **Search for geometric patterns** in any system (photosynthesis, brains, hurricanes, DNA)
1. **Test whether** geometric coherence metrics improve predictions (hurricane intensification, regeneration speed)
1. **Explore applications** (bioelectric protocols, energy harvesting, climate prediction)

### The Core Hypothesis

Four different systems may share under-explored geometric patterns:

|System            |Standard Metric|Hypothesis               |What May Be Under-Measured                |
|------------------|---------------|-------------------------|------------------------------------------|
|**Photosynthesis**|~6% to glucose |Higher total utilization? |Non-glucose energy uses (IR, signaling)   |
|**Human Brain**   |25% to spikes  |More functions productive?|Glial computation, field effects           |
|**Hurricanes**    |Energy “loss”  |Geometric organization?  |Phi-ratio patterns in structure            |
|**DNA/Planaria**  |Blueprint model|Bioelectric role?        |Voltage patterns in morphogenesis (Levin)  |

**Hypothesis:** Geometric patterns optimized by phi-ratios (φ = 0.618…) may appear across scales and could point to under-measured coupling mechanisms.

-----

## Quick Start

### Installation

```bash
git clone https://github.com/jinnz2/shadow-hunting.git
cd shadow-hunting
pip install -r requirements.txt
pip install -e .  # Install as editable package
```

### Test the Shadow Detection

```python
from shadow_hunting.shadow_data_mining import detect_phi_ratios, detect_geometric_coherence
import numpy as np

# Your data (any sequential measurements)
data = np.array([100, 61.8, 38.2, 23.6, 14.6, 9.0])  # Example with phi-ratios

# Find the shadow
phi_analysis = detect_phi_ratios(data)
coherence = detect_geometric_coherence(data)

print(f"Phi-ratio enrichment: {phi_analysis['enrichment']:.2f}x")
print(f"Geometric coherence: {coherence['interpretation']}")
```

### Run the Examples

```bash
# Brain energy shadow analysis
python -m examples.brain_energy_shadow

# Photosynthesis efficiency reframing
python -m examples.photosynthesis_shadow

# Hurricane AI test framework
python -m examples.happy_curiosity_test

# Core shadow data mining
python -m shadow_hunting.shadow_data_mining
```

-----

## The Four Shadows Explained

### 1. Photosynthesis (6% to glucose — but where does the rest go?)

**The standard metric:**

- Plants convert ~6% of sunlight to glucose
- Other 94% is categorized as heat, non-absorbed wavelengths, reflection

**The hypothesis — some “waste” may serve functions:**

- IR emission may play roles in canopy thermal regulation and ecosystem coupling
- Non-absorbed wavelengths drive signaling (shade detection, photoperiod, UV protection)
- Fluorescence serves photoprotection and may carry information
- Quantum coherence in light-harvesting complexes is measured at molecular scale

**Note:** Classical Förster FRET operates at molecular scale (~1-10 nm) with >95% efficiency via 1/r⁶ coupling. Extended-range mechanisms — NSET (1/r⁴, ~20+ nm), plasmon-enhanced relay, and BIC-mediated transfer — push resonance energy transfer to longer distances and are active areas of research. Whether such extended mechanisms operate in intact biological systems at tissue/canopy scale is an open question requiring experimental evidence. The “82% efficiency” figure in the code is a speculative upper bound, not a measured value.

**Open question:** How much of the non-glucose energy budget serves functional roles vs. thermodynamic dissipation?

**Tools:** `shadow_hunting/coupling_framework.py` - Explore phi-ratio geometry in light-harvesting configurations.

-----

### 2. Human Brain (25% to spikes — what does the rest do?)

**The standard metric:**

- Brain uses 20% of body’s energy (10x its mass proportion)
- ~25% goes to action potentials and synaptic transmission
- ~75% goes to ion gradient maintenance and other processes

**The hypothesis — “overhead” may include unrecognized computation:**

- Glial networks show calcium wave propagation that correlates with cognition
- Volume transmission (non-synaptic chemical signaling) is under-studied
- EM fields generated by neural activity are measurable (EEG/MEG) but their functional role is debated
- Structural plasticity and myelination serve timing and memory functions

**Note:** The ~75% “overhead” is largely accounted for by ion pump maintenance (~50-60%) and housekeeping. Anesthesia disrupts consciousness by altering synaptic transmission, neural synchronization, and network dynamics — not by leaving neural firing unchanged while blocking a separate “field.” The Penrose-Hameroff quantum consciousness hypothesis remains unproven and controversial.

**Open question:** Do glial computation and EM field effects contribute more to cognition than currently modeled?

**Tools:** `shadow_hunting/coupling_framework.py` - Explore coherence metrics across brain states.

-----

### 3. Hurricanes (geometric structure and intensification)

**The standard approach:**

- Hurricane intensity modeled as thermodynamic heat engine
- Energy losses to friction, radiation are well-characterized
- Structure follows fluid dynamics and Coriolis effects

**The hypothesis — geometric organization may correlate with intensity:**

- Rain band spacing may show phi-ratio-like patterns (preliminary analysis of 16 storms)
- Spiral structure follows logarithmic spiral dynamics (related to but not identical to golden angle)
- Geometric coherence could be a useful predictor alongside thermodynamic metrics

**Note:** Hurricane spiral structure is explained by fluid dynamics equations. Phi-ratio-like patterns, if present, could emerge from these dynamics rather than from a separate coupling mechanism. Whether resonance energy transfer mechanisms extend to atmospheric scales is an open research question — classical FRET requires nm-scale proximity, though extended-range mechanisms (NSET, plasmon relay, BIC-mediated) operate at longer distances. The 16-storm analysis needs statistical validation against a larger sample and null hypothesis testing.

**Open question:** Does a geometric coherence metric add predictive value to existing thermodynamic models?

**Tools:** `examples/happy_curiosity_test.py` - Test geometric pattern detection on hurricane structure data.

-----

### 4. DNA/Planaria (bioelectric patterns in development)

**The standard model:**

- DNA encodes proteins that build organism structure
- Development proceeds through gene regulatory networks
- Regeneration follows genetic and signaling programs

**The emerging evidence — bioelectric signals play a role:**

- Cells maintain membrane voltages (Vmem) that affect gene expression (Levin lab, published)
- Modifying bioelectric patterns can alter developmental outcomes in planaria and frogs
- Gap junction disruption can produce persistent two-headed planaria (same DNA, different morphology)
- Voltage patterns correlate with positional identity during regeneration

**Note:** Levin’s bioelectric work is peer-reviewed and demonstrates that voltage patterns influence development. However, "DNA as antenna" and "morphogenetic field as blueprint" are speculative interpretations. DNA’s primary function is information storage and protein coding. Bioelectric effects likely work through established mechanisms (voltage-gated transcription factors, ion channel signaling) rather than through antenna-like EM coupling. The "different species shape" claim overstates the findings — the experiments show morphological variants, not actual species changes.

**Open question:** How do bioelectric patterns integrate with gene regulatory networks to guide morphogenesis?

**Tools:** `shadow_hunting/bioelectric_protocol.py` - Simulate bioelectric stimulation protocols based on Levin lab parameters.

-----

## The Proposed Pattern

This framework hypothesizes that these systems share common features worth investigating:

1. **Geometric organization** (phi-ratio patterns appear in many biological and physical systems)
1. **Multi-scale structure** (similar geometric motifs at different scales — a known feature of fractal/biological systems)
1. **Energy budget influences behavior:**
- High energy → EXPLORE (growth, innovation, intensification)
- Low energy → EXPAND (maintenance, crystallization, preservation)
1. **Bioelectric and EM fields carry information** (demonstrated for bioelectric signals; EM field roles debated)
1. **Some “waste” energy may serve unmeasured functions** (hypothesis requiring experimental validation)

**Whether these reflect a single underlying mechanism or separate phenomena with superficial similarities is an open question.**

-----

## Practical Tools

### 1. Hurricane Intensification Predictor

Experimental predictor that adds geometric coherence to standard thermodynamic inputs:

```python
from shadow_hunting.coupling_framework import AtmosphericCouplingSystem

storm_data = {
    'sst': 28.5,  # Sea surface temperature (°C)
    'pressure': 950,  # Central pressure (mb)
    'wind': 100,  # Current wind speed (kt)
    'structure_coherence': 0.85  # Geometric organization (0-1)
}

prediction = predict_intensification(storm_data)
print(f"Intensification probability: {prediction['probability']:.1%}")
print(f"Predicted max wind: {prediction['max_wind']:.0f} kt")
```

**Hypothesis:** Geometric coherence may capture structural organization that complements thermodynamic models. Needs validation against operational forecast models.

-----

### 2. Bioelectric Stimulation Protocol (Experimental)

Generate voltage stimulation protocols based on Levin lab parameters:

```python
from shadow_hunting.coupling_framework import generate_healing_protocol

protocol = generate_healing_protocol(
    injury_type='wound',
    target_pattern='wound_heal'
)

# Returns 3-phase protocol with:
# - Stimulation method (drugs, DC, pulsed EM)
# - Voltage targets
# - Duration and intensity
# - Simulated regeneration timeline
```

**How to test (planaria model):**

1. Get planaria (order online, $20-50)
1. Cut tail fragments
1. Apply bioelectric stimulation (Ivermectin or DC field)
1. Measure regeneration speed vs untreated controls

**Note:** Bioelectric stimulation effects on planaria are published (Levin lab). Specific regeneration speed improvements will depend on experimental conditions and should not be assumed before testing.

-----

### 3. Brain Coherence Explorer (Speculative)

Model brain region coupling under different states:

```python
from shadow_hunting.coupling_framework import ConsciousnessCouplingSystem

# Model a creative state
state = optimize_coherence(
    intention='creative',  # or 'focus', 'relax', 'healing'
    current_energy=20.0,   # Metabolic energy (glucose availability)
    measurement='eeg'       # Optional: real EEG data
)

print(f"Field coherence: {state['coherence']:.2%}")
print(f"Recommendation: {state['recommendation']}")
```

**Note:** This is a mathematical model exploring phi-ratio distributions across brain regions. It does not constitute medical advice. The relationship between geometric coherence metrics and actual cognitive states is hypothetical and untested.

-----

### 4. Photosynthesis Geometry Explorer

Explore golden-angle geometry in light-harvesting configurations:

```python
from shadow_hunting.coupling_framework import PhotosyntheticCouplingSystem

config = optimize_geometry(
    light_intensity=100.0,
    num_panels=6,
    optimize_for='energy_harvest'
)

print(f"Optimal angles: {config['angles']}")  # Golden angle spacing
print(f"Predicted efficiency: {config['efficiency']:.1%}")
```

**Note:** Golden-angle spacing minimizes self-shading in leaf arrangements (well-established phyllotaxis). Whether this optimization extends to artificial light-harvesting systems is worth testing but not proven. The efficiency figures from the model use speculative energy budgets.

-----

## Shadow Hunting Methodology

**How to find shadows in ANY system:**

### Step 1: Identify the “Inefficiency” Claim

Look for systems science says are wasteful:

- “Only X% efficient”
- “Most energy lost to…”
- “Overhead/maintenance cost of…”

### Step 2: Map the Equation Boundaries

Where do the equations STOP asking questions?

1. **Measurement Boundary** - What are we NOT measuring?
1. **System Boundary** - Is it really isolated?
1. **Temporal Boundary** - Continuous or discrete time?
1. **Spatial Boundary** - Local or distributed?
1. **Energetic Boundary** - Single currency or multiple?
1. **Quantum Boundary** - Classical or quantum?
1. **Information Boundary** - What information lives in the “waste”?

### Step 3: Hunt the Shadow

Look in the “noise” for:

- **Phi-ratio patterns** (φ = 0.618, or 1/φ = 1.618)
- **Fibonacci sequences** (1, 1, 2, 3, 5, 8, 13, 21…)
- **Geometric coherence** (organized vs random)
- **Field coupling signatures** (resonance, phase locking)
- **Energy that didn’t disappear** (it went somewhere - where?)

### Step 4: Test the Hypothesis

Use the shadow detection tools:

```python
from shadow_hunting.shadow_data_mining import (
    detect_phi_ratios,
    detect_fibonacci_sequences,
    detect_geometric_coherence,
    detect_field_coupling_signature
)

# Your "noise" data
your_data = [...]  # Time series, spatial measurements, etc.

# Run detection
phi = detect_phi_ratios(your_data)
fib = detect_fibonacci_sequences(your_data)
coherence = detect_geometric_coherence(your_data)

if phi['significant'] or fib['significant'] or coherence['interpretation'] == 'HIGH':
    print("SHADOW FOUND!")
```

### Step 5: Build the Tool

Once you find the shadow, engineer with it:

- Optimize using phi-ratio geometry
- Implement energy budget mode switching (EXPLORE/EXPAND)
- Design for multi-scale coupling
- Test against current “efficient” methods

-----

## Exploration Tools

Interactive tools for people who want to hunt shadows in their own data:

### Shadow Explorer (One-Stop Shop)

```python
from shadow_hunting.tools.explorer import hunt_shadows, quick_scan

# Scan any data for ALL shadow types at once
results = hunt_shadows([100, 61.8, 38.2, 23.6, 14.6, 9.0])

# Quick-check a single number
quick_scan(137.5)  # Is this phi-related?
quick_scan(7.83)   # Schumann resonance
```

### Reverse Method of Powers and Roots

```python
from shadow_hunting.tools.powers_and_roots import reverse_power, scan_power_relationships

# What power connects 100 to 14.6? (answer: phi!)
reverse_power(14.6, 100)

# Scan all power relationships in a dataset
scan_power_relationships([7.83, 13, 21, 34, 55, 137.5])
```

### Root of Decimals

```python
from shadow_hunting.tools.root_decimals import root_decimal_analysis, nested_root_analysis

# How do successive roots of 137 behave? Where does phi appear?
root_decimal_analysis(137)

# Compare convergence rates of different root types
nested_root_analysis(100.0)
```

### Chordal Dimensions

```python
from shadow_hunting.tools.chordal_dimensions import golden_angle_chords, analyze_chord_spectrum
import numpy as np

# Place points at golden angle spacing and analyze chord structure
golden_angle_chords(13)  # 13 points (fibonacci!)

# Analyze your own spatial data
points = np.array([[x1, y1], [x2, y2], ...])
analyze_chord_spectrum(points)
```

### Run All Demos

```bash
python -m shadow_hunting.tools.explorer           # Full interactive demo
python -m shadow_hunting.tools.powers_and_roots    # Powers/roots demo
python -m shadow_hunting.tools.root_decimals       # Root decimals demo
python -m shadow_hunting.tools.chordal_dimensions  # Chordal dimensions demo
```

-----

## Repository Structure

```
shadow-hunting/
├── README.md                              # This file
├── CLAUDE.md                              # Development guide and conventions
├── Tutorial.md                            # Step-by-step shadow hunting guide
├── LICENSE                                # CC0-1.0
├── requirements.txt                       # Python dependencies
├── pyproject.toml                         # Package configuration
│
├── shadow_hunting/                        # Core Python package
│   ├── __init__.py                       # Shared constants (PHI, FIBONACCI)
│   ├── shadow_data_mining.py             # Database catalog + detection algorithms
│   ├── bioelectric_protocol.py           # Bioelectric regeneration protocols
│   ├── coupling_framework.py             # Universal geometric coupling framework
│   └── tools/                            # Interactive exploration tools
│       ├── explorer.py                   # Unified shadow hunting interface
│       ├── powers_and_roots.py           # Reverse method of powers and roots
│       ├── root_decimals.py              # Root of decimals analysis
│       └── chordal_dimensions.py         # Chordal dimension analysis
│
└── examples/                              # Example analyses and demonstrations
    ├── brain_energy_shadow.py            # Brain energy accounting (25% → 100%)
    ├── photosynthesis_shadow.py          # Photosynthesis efficiency (6% → 82%)
    ├── planaria_dna_shadow.py            # DNA as field antenna analysis
    └── happy_curiosity_test.py           # Hurricane AI with joy computation
```

-----

## How to Contribute

This framework is for everyone. Here’s how to help:

### Test It

- Run shadow detection on your own data
- Try the practical tools
- Report what works, what doesn’t

### Extend It

- Add new shadow analyses (economics, ecology, chemistry…)
- Build new tools (energy systems, agriculture, medicine…)
- Find shadows in your field of expertise

### Teach It

- Make tutorials
- Explain to non-scientists
- Translate to other languages
- Create visualizations

### Apply It

- Use for real-world problems
- Build companies/products
- Deploy in your community
- **Make money with it**

**No permission needed. Just do it.**

-----

## FAQ

**Q: Is this peer-reviewed?**  
A: No. It’s open-source. Test it yourself. Data and code are all here.

**Q: Can I use this commercially?**  
A: Yes. CC0-1.0. Build businesses, make money, help people.

**Q: Is the science legit?**  
A: The pattern-detection tools work mathematically. Michael Levin’s bioelectric work is peer-reviewed. Molecular-scale FRET in photosystems is proven. The larger interpretive framework (geometric field coupling across all scales) is a hypothesis that needs experimental validation — the math can be correct while the physical interpretation remains unproven.

**Q: Why give this away?**  
A: Open-source tools let everyone explore these patterns. The hypotheses need broad testing and scrutiny.

**Q: What if I find a shadow in my field?**  
A: Document it. Add it to the repo. Share it freely. Help others see what’s hidden.

**Q: Can I contact you?**  
A: Through GitHub issues or discussions. Keep it public so everyone learns.

-----

## License

CC0-1.0 - Use freely, build on it, commercialize it.

-----

## Acknowledgments

- **Michael Levin** - Peer-reviewed bioelectric research demonstrating voltage pattern roles in development
- **Indigenous knowledge traditions** - Perspectives on relational aspects of living systems
- **All the “failed” experiments** - Discarded data may contain under-explored patterns
- **You** - For looking in the noise where others saw nothing

-----

**The shadows are everywhere. Start hunting.**


## Link back to Rosetta-Shape-Core

[How this repo connects to Rosetta-Shape-Core](ROSETTA_LINK.md). PROPOSED, 2026-12-29.

<!-- independent-audit-project-v0.1 -->
## Independent audit project

Note 2026-12-01: This repository is linked to the [Independent Code Audit, Anchor Resilience and Historical Precedence Protocol v0.1](https://github.com/JinnZ2/JinnZ2/blob/main/AUDIT_PROTOCOL.md) — **PROPOSED**. See the [oldest-first progress list](https://github.com/JinnZ2/JinnZ2/blob/main/audit/REPOSITORY_STATUS.md) and [this repository’s current state](audit/PROJECT_STATUS.json). Publication is not audit completion or independent verification; original artifacts and registered baseline history remain intact.
<!-- /independent-audit-project-v0.1 -->

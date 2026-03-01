# Predator-Prey Simulation - Agent-Based Modeling

**Author:** Luis Fernando Monjaraz Briseño

## Project Description

This Jupyter notebook implements an agent-based simulation of predator-prey dynamics using a grid-based environment. The simulation models the interactions between sheep (prey) and wolves (predators), demonstrating population dynamics, energy transfer, and ecological relationships through object-oriented programming.

## Simulation Concept

The predator-prey model is based on the **Lotka-Volterra equations**, which describe cyclical population fluctuations in ecology:

$$\frac{dP}{dt} = \alpha P - \beta PH$$
$$\frac{dH}{dt} = \delta PH - \gamma H$$

Where:
- $P$ = predator population
- $H$ = prey population
- $\alpha, \beta, \gamma, \delta$ = interaction coefficients

## Key Components

### Environment
- **Grid Size:** 50×50 cells
- **Grass:** Renewable resource that regrows every 30 time steps
- **Toroidal Topology:** Edges wrap around (continuous space)

### Agents

#### Sheep (Prey)
- **Energy Gain:** 4 units from grass
- **Energy Cost:** 1 per movement
- **Reproduction:** 4% probability per time step
- **Maximum Population Cap:** 1000 (to prevent overflow)
- **Action:** Move randomly, eat grass, reproduce

#### Wolves (Predators)
- **Energy Gain:** 20 units from eating sheep
- **Energy Cost:** 2 per movement
- **Initial Population:** 50 individuals
- **Energy Requirement:** Need energy > 0 to survive
- **Action:** Move randomly, hunt sheep, reproduce

## Simulation Parameters

```python
initial_number_sheep = 100
initial_number_wolves = 50
sheep_gain_from_food = 4
wolf_gain_from_food = 20
sheep_reproduce = 0.04
wolf_reproduce = 0.07
grass_regrowth_time = 30
grid_size = 50
max_sheep = 1000
```

## Class Definitions

### Sheep Class

```python
class Sheep:
    - energy: Current energy level
    - x, y: Position on grid
    
    Methods:
    - move(): Random movement (±1 in x or y)
    - eat_grass(): Gain energy from grass
    - reproduce(): Create new sheep at energy threshold
```

### Wolf Class

```python
class Wolf:
    - energy: Current energy level
    - x, y: Position on grid
    
    Methods:
    - move(): Random movement
    - eat_sheep(): Hunt and consume sheep
    - reproduce(): Create new wolf at energy threshold
```

## Simulation Mechanics

### Each Time Step

1. **Grass Regrowth:** Restore grass if regrowth timer expires
2. **Agent Movement:** Each animal moves to adjacent cell
3. **Energy Costs:** Movement consumes energy
4. **Feeding:**
   - Sheep eat grass at current location
   - Wolves hunt sheep at current location
5. **Reproduction:** Animals reproduce based on energy and probability
6. **Death:** Animals with zero energy die

### Population Dynamics

The simulation exhibits:
- **Predator Boom:** When prey abundant → wolf population increases
- **Prey Collapse:** When wolves fed → sheep population decreases
- **Predator Recession:** When prey scarce → wolf population falls
- **Prey Recovery:** When predators scarce → sheep population increases
- **Cyclic Behavior:** Populations oscillate in predictable patterns

## Libraries Used

- `numpy` - Grid management and calculations
- `random` - Stochastic behavior (movement, reproduction)
- `matplotlib` - Visualization of population dynamics
- (Optional) Seaborn for enhanced visualizations

## Expected Population Cycles

The simulation should show:
1. **Phase 1:** High prey, few predators → beneficial for sheep
2. **Phase 2:** Abundant food → predators increase
3. **Phase 3:** High predators, declining prey → predators decrease
4. **Phase 4:** Low predators, recovering prey → cycle repeats

## How to Run

1. Ensure Python 3.x is installed
2. Install required packages:
   ```bash
   pip install numpy matplotlib
   ```
3. Run the notebook:
   ```bash
   jupyter notebook "Predator-Prey Simulation.ipynb"
   ```

## Simulation Workflow

1. Initialize sheep and wolves with random positions and energy
2. Create grass grid (all cells have grass initially)
3. Run simulation for N time steps:
   - Update grass regrowth timers
   - Process each sheep and wolf
   - Track population sizes
4. Visualize population dynamics over time

## Visualizations

The notebook produces:
- **Population Time Series:** Line plot of sheep and wolf counts
- **Population Phase Space:** Predator vs Prey plot
- **Grid Visualization:** Spatial distribution of agents
- **Statistical Analysis:** Average populations and cycles

## Population Metrics

Track over time:
- Number of sheep alive
- Number of wolves alive
- Total grass available
- Energy levels per animal
- Generation count

## Ecological Insights

The simulation demonstrates:

### Predator-Prey Cycle
- Populations oscillate with phase lag
- Prey peaks before predators
- Predators decline when prey scarce

### Energy Transfer
- Grass → Sheep (10% efficiency typical)
- Sheep → Wolves (energy transfer up food chain)

### Density-Dependent Factors
- Overpopulation limits food availability
- Competition increases survival pressure

### Stochastic Effects
- Random reproduction adds variability
- Random movement creates spatial patterns

## Mathematical Model Basis

**Lotka-Volterra Extensions:**
- Includes grass as energy source
- Discrete time steps (not differential equations)
- Spatial component (grid) affects interactions
- Added reproduction and death mechanics

## Equilibrium Analysis

In balanced conditions:
- Predators and prey reach equilibrium
- Population cycles show consistent amplitude
- Energy flow through ecosystem is stable

## Potential Extensions

1. **Add herbivores:** Multiple prey species
2. **Add carnivores:** Multiple predator species
3. **Age structure:** Individuals have lifespan
4. **Disease:** Population control mechanism
5. **Migration:** Animals moving edges
6. **Spatial heterogeneity:** Grass patches
7. **Energy optimization:** Intelligent movement
8. **Genetic traits:** Evolution simulation

## File Structure

```
.
├── Predator-Prey Simulation.ipynb
└── README.md
```

## Biological Realism

The model simplifies real ecosystems but captures:
- Energy flow through food webs
- Population feedback mechanisms
- Predator-prey interactions
- Resource limitation effects
- Reproduction under good conditions

## Parameters to Experiment With

- **Sheep Reproduction Rate:** Affects prey population growth
- **Wolf Reproduction Rate:** Affects predator population growth
- **Energy Gains:** Affects survival rates
- **Grid Size:** Affects encounter rates
- **Population Caps:** Affects equilibrium points

## How to Interpret Results

- **Cyclic Oscillations:** Normal predator-prey behavior
- **Extinction:** Parameter imbalance (usually predators starve)
- **Equilibrium:** Stable population ratios
- **Chaos:** Chaotic dynamics with sensitive parameters

## Technologies Used

- Python 3.x
- NumPy for grid and numerical operations
- Random for stochastic processes
- Matplotlib for visualization

## Learning Objectives

This project demonstrates:
- Agent-based modeling concepts
- Object-oriented programming with agents
- Population dynamics simulation
- Predator-prey ecology
- Discrete event simulation
- Stochastic processes
- Energy flow in ecosystems
- Systems thinking and dynamics
- Visualization of simulation results

## Real-World Applications

- **Conservation:** Predict extinction risks
- **Wildlife Management:** Hunting regulations
- **Livestock:** Predator control strategies
- **Climate Impact:** How environmental change affects populations
- **Fisheries:** Sustainable harvesting

## Notes

- Simulation is stochastic (randomness affects outcomes)
- Each run produces slightly different dynamics
- Parameters strongly affect population stability
- Grid wrapping (torus) prevents boundary effects
- Energy is conserved through ecosystem

## Troubleshooting

**Issue: Populations go extinct immediately**
- Solution: Increase sheep reproduction or grass energy

**Issue: Only sheep survive**
- Solution: Decrease wolf reproduction or increase wolf energy gain

**Issue: Only wolves survive**
- Solution: Increase sheep reproduction or decrease wolf energy cost

**Issue: Chaotic dynamics**
- Solution: Adjust parameters for stability; reduce randomness

## Future Directions

- Implement graph-based movement
- Add environmental stress/climate
- Include disease mechanics
- Add age-based reproduction
- Implement learning agents
- Create spatial heterogeneity

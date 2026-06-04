# Mauremys Serious Game

## Overview

**Mauremys Serious Game** is an educational browser-based serious game developed to communicate ecological and conservation concepts using real monitoring data from *Mauremys rivulata*. The game was created as an initial pilot to explore how telemetry, temperature, habitat use, and behavioral information can be transformed into an interactive learning experience for students, researchers, environmental managers, conservation practitioners, and the general public.

The project aims to connect scientific research, environmental education, and open science by presenting real ecological data in a more accessible and engaging format.

## Scientific Background

Freshwater turtles are important components of aquatic and semi-aquatic ecosystems. Their movement patterns, habitat use, basking behavior, thermal ecology, and responses to environmental conditions can provide valuable information for population management and conservation planning.

This game is inspired by ecological monitoring data collected for *Mauremys rivulata*, including information related to telemetry, spatial behavior, temperature, activity, and habitat use. The game is not intended to replace scientific analyses, but to translate ecological processes into an interactive educational tool.

## Main Objective

The main objective of this serious game is to promote environmental education and science communication through an interactive experience based on real ecological monitoring data.

More specifically, the game aims to:

1. Present basic concepts of movement ecology and freshwater turtle conservation.
2. Illustrate how telemetry can be used to understand animal behavior.
3. Demonstrate the relationship between temperature, basking, activity, and habitat use.
4. Encourage public engagement with biodiversity conservation.
5. Provide an open-source pilot model for future educational games based on ecological data.

## Game Concept

The player controls a *Mauremys rivulata* individual in a semi-aquatic environment. During gameplay, the player explores the landscape, moves through aquatic and terrestrial habitats, interacts with ecological variables, and learns about the species through educational information cards.

The game integrates scientific concepts such as:

. Telemetry-based movement
. Habitat selection
. Thermoregulation
. Basking behavior
. Aquatic and terrestrial habitat use
. Environmental risks
. Seasonal ecological variation
. Conservation challenges

## Current Version

This is an early pilot version developed in a short period as a proof of concept. The current version is functional and can be played directly in a web browser, but it is still under development.

Future versions may include more realistic graphics, improved gameplay mechanics, ecological missions, interactive maps, predator simulation, environmental disturbance events, advanced telemetry visualization, and stronger integration with real datasets.

## How to Run the Game

The game can be executed directly in a web browser.

### Option 1. Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Double-click the main HTML file, usually:

```bash
index.html
```

4. The game will open directly in your default browser.

### Option 2. Run through a local server

For better compatibility, especially if the game uses external assets, JavaScript modules, or local data files, you can run it through a local server.

Using Python:

```bash
python -m http.server 8000
```

Then open your browser and access:

```bash
http://localhost:8000
```

## Repository Structure

A suggested structure for the repository is:

```bash
Mauremys-Serious-Game/
│
├── index.html              # Main game file
├── README.md               # Project documentation
├── assets/                 # Images, icons, textures, sounds, and other assets
├── css/                    # Stylesheets
├── js/                     # JavaScript files and game logic
├── data/                   # Ecological or telemetry data used in the game
├── docs/                   # Additional documentation
└── tutorial/               # Tutorial files or instructions
```

The actual structure may vary depending on the current version of the game.

## Educational Features

The game may include, or is planned to include, the following educational features:

. Interactive tutorial explaining the basic gameplay
. Information cards about *Mauremys rivulata* ecology
. Telemetry-based movement visualization
. Temperature and basking-related information
. Habitat-use interpretation
. Ecological missions based on conservation challenges
. Explanatory panels on monitoring methods
. Open access educational material

## Scientific Themes Covered

The game is designed to introduce or illustrate the following scientific themes:

### Movement Ecology

The game uses the concept of animal movement to show how individuals use space over time and how telemetry data can reveal spatial behavior.

### Telemetry

Telemetry is presented as a monitoring tool that allows researchers to track animals remotely and collect information about location, movement, temperature, and activity.

### Thermoregulation

Because freshwater turtles depend on external heat sources to regulate body temperature, the game includes the concept of basking and temperature variation.

### Habitat Use

The game emphasizes the importance of aquatic and terrestrial habitats for freshwater turtles, including wetlands, basking sites, refuge areas, and movement corridors.

### Conservation

The game highlights how ecological data can support conservation decisions, habitat management, and population monitoring.

## Target Audience

This serious game is intended for:

. Students
. Teachers
. Researchers
. Environmental educators
. Conservation practitioners
. Environmental managers
. NGOs and protected area staff
. General public interested in biodiversity and conservation

## Planned Improvements

Future versions may include:

. More realistic 3D graphics
. Improved turtle movement and camera perspective
. Better gameplay mechanics
. Mission-based structure
. Interactive telemetry map
. Real-time path tracking
. More detailed ecological information cards
. Predator and disturbance simulation
. Seasonal variation scenarios
. Temperature-based activity responses
. Habitat quality indicators
. Open educational modules for schools and universities
. Integration with real telemetry datasets
. Improved user interface and accessibility

## Possible Research and Publication Potential

This project may serve as the basis for a scientific or educational publication focused on serious games, environmental education, conservation communication, or the use of ecological data in digital learning tools.

Potential publication themes include:

. Serious games for conservation education
. Open-source tools for communicating movement ecology
. Telemetry data as a basis for interactive environmental education
. Digital games as science communication tools
. Educational approaches for freshwater turtle conservation

Potential journals may include:

. *International Journal of Serious Games*
. Journals focused on environmental education
. Journals focused on conservation communication
. Journals focused on digital learning and ecological education

## Species

**Scientific name:** *Mauremys rivulata*
**Common name:** Balkan terrapin or Balkan pond turtle
**Taxonomic group:** Freshwater turtle
**Ecological relevance:** Semi-aquatic turtle species associated with freshwater and wetland environments.

## Data Use

The game is inspired by real ecological monitoring data. Any use of raw telemetry or biological data should respect the ownership, authorship, ethical considerations, and data-sharing agreements associated with the original research project.

If real datasets are included in this repository, users should not reuse, redistribute, or publish them without permission from the data owners and project collaborators.

## Open Science Statement

This project supports open science by encouraging transparent, accessible, and educational use of ecological knowledge. The game is intended to make scientific information more understandable and engaging without compromising the integrity of the original research data.

## Disclaimer

This game is an educational and experimental tool. It does not represent a complete ecological model and should not be used for management decisions without formal scientific analysis. Ecological interpretations presented in the game are simplified for educational purposes.

## Authors

**Maurivan Vaz Ribeiro**
**Ana Štih Koren**
**Dragica Šalamon**

Additional collaborators may be included in future versions according to their contribution to the scientific data, game development, educational content, or publication process.

## Citation

If you use or refer to this project, please cite the repository and associated scientific publications when available.

Suggested citation format:

```text
Ribeiro, M. V., Štih Koren, A., & Šalamon, D. Mauremys Serious Game: an open-source educational game based on ecological monitoring data of Mauremys rivulata. GitHub repository.
```

## License

This project can be distributed under an open-source license. A suitable option is:

```text
MIT License
```

or, for educational/scientific reuse with attribution:

```text
Creative Commons Attribution 4.0 International License (CC BY 4.0)
```

The final license should be selected according to the intended use of the code, images, data, and educational materials.

## Contact

For questions, suggestions, or collaboration proposals, please contact:

**Maurivan Vaz Ribeiro**
Email: [maurivan.bio@gmail.com](mailto:maurivan.bio@gmail.com)

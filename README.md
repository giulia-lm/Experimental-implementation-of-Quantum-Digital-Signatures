# Experimental implementation of Quantum Digital Signatures using phase-coded coherent states
This implementation is based on ["Experimental demonstration of quantum digital signatures using phase-encoded coherent states of light"](https://www.nature.com/articles/ncomms2172#Abs1), which proposes an experimental quantum signature system using phase-coded coherent state interference. 

## Description
This project simulates the protocol proposed in the paper using photonic quantum computing tools. It includes the preparation of coherent states, their distribution to recipients, interference through a multiport, and verification under different conditions (honest or dishonest sender). The results illustrate the robustness of the protocol and its potential for secure quantum communication.

## Getting Started

### Libraries used
- strawberryfields 
> Note: This library uses a deprecated function from SciPy. If you want to run the notebook locally, make sure to downgrade your SciPy version to < 1.14. For example: 
> `pip install scipy==1.13`


### Project files
- `optic_qds.ipynb`: The main file containing the full implementation of the protocol, explanations of the scheme, and results. (I highly recommend reading the original paper to complement this notebook.)
- `entropy_mixed.py`: A small side project that reproduces one of the figures from the paper, for fun and extra exploration.

## Contributing
Pull requests are welcome! Feel free to submit bug fixes, improvements, or new features.

## License
[MIT](https://choosealicense.com/licenses/mit/)

## Notes
This simulation is part of a summer research project for the "XXVII VERANO de la Investigación en Ciencias y Humanidades del Estado de Morelos" program, supervised by Dr. Carlos Andrés González Gutiérrez. 
For a more detailed, formal, and Spanish explanation of the project, you can find the article and poster here:
- [Article](https://drive.google.com/file/d/1p0_Cs3X1CaugVWzyBt4AJBTwxSuwQ0H7/view?usp=sharing)
- [Poster](https://drive.google.com/file/d/1ARn4qBoio0UJpAqriaO51xMMr_RCgBFC/view?usp=sharing)

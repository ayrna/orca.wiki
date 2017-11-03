Welcome to the orca wiki!

# Roadmap

## API homogenization 

We need to standardize several aspects of methods (https://github.com/ayrna/orca/issues/6)
- Define common 'abstract' interface for all the methods, including functions that are not used in the experimenter but can be used externally (for instance train/test methods). 
- Code documentation, indentation, variable naming convention...
- Evaluate switch vs. functions as parameters

## Known errors and limitations

We have some errors and limitations to improve: 

- [ Handling folds execution failure #8 ] (https://github.com/ayrna/orca/issues/8)
- [ Parameters processing can confuse parameters with similar name #7 ](https://github.com/ayrna/orca/issues/7)

## Basic tests for all the methods 

This is mandatory to verify code correctness and ease within-versions and portability work (including Octave and Windows support).

## Portability

Portability affects to: 
- Matlab's versions
- Octave Support
- Windows support

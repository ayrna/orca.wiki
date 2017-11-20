Roadmap TODO and Roadmap DONE

# Roadmap

## Basic tests for all the methods (DONE)

This is mandatory to verify code correctness and ease within-versions and portability work (including Octave and Windows support).
- Method level: parameter(s) + dataset + expected performance 
- Script level: scripts with CV parameter(s) + dataset + expected performance 


## Portability (DONE)

Tested platforms: 
- [Matlab's versions](https://github.com/ayrna/orca/issues/5) (DONE)
- Windows support
  - Tested on Windows 10: Matlab 2017b and Octave 4.2
  - Windows 8.1: Matlab 2016b and Octave 4.2
- Linux support:
  - Tested on Linux Mint/Ubuntu 17.1: Matlab 2009a, 2013b, 2016b, 2017b and Octave 4.0
  - Tested on Debian 7: Matlab 2009a

## Known errors and limitations

We have some errors and limitations to improve: 

- [ Handling folds execution failure #8 ] (https://github.com/ayrna/orca/issues/8)
- [ Parameters processing can confuse parameters with similar name #7 ](https://github.com/ayrna/orca/issues/7)
- Errors with highly imbalanced datasets, see [Issue #9](https://github.com/ayrna/orca/issues/9)

## Datasets and experimental design functionallity

- Add datasets loading tools
- Add k-fold and hold-out experimental designs provided a dataset name
- Perform experiments in all the datasets of a folder

## Website

- Website with instalation, tutorials (scripts, code example), references...

## API homogenization 

We need to standardize several aspects of methods (https://github.com/ayrna/orca/issues/6)
- Define common 'abstract' interface for all the methods, including functions that are not used in the experimenter but can be used externally (for instance train/test methods). 
- Code documentation, indentation, variable naming convention...
- Evaluate switch vs. functions as parameters

## Add methods

- There are some pending methods to include, although some of them can be hard to include here (https://github.com/ayrna/orca/issues/2)
- We have many proposals done in different papers that can be included to ease algorithms usability. 

## Code quality

- We have some methods that have to be divided in several methods to simplify the code (an example is experiments post-processing steps)
- Matlab has a coding guide that we may follow:
  - https://blogs.mathworks.com/loren/2011/02/10/book-review-the-elements-of-matlab-style/
  - https://es.mathworks.com/matlabcentral/newsreader/view_thread/15500
  - https://blogs.mathworks.com/pick/2011/01/14/good-matlab-coding-practices/
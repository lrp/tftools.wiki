# Optimal Transfer Functions

## The Problem:

During the process of characterizing parts of the interferometer during the commissioning process, we need to make transfer function estimates. These are used for many different purposes and have many different requirements. We would like to make these transfer function estimates faster, using less drive amplitude, and with a better resulting information extraction.

---

***Features of the Solution:***

1. Make model of the system to identify (e.g. simple pendulum w/ white noise in the readout)
1. Define cost function (e.g. weighted sum of the squares of the variances of the frequency and Q)
1. Calculate optimum excitation waveform assuming Gaussian readout noise (e.g. colored, Gaussian noise)
1. Make Measurement.
1. Calculate the Fisher Information.
1. Use #5 to perturb excitation waveform.
1. Repeat steps #4-6 until Cost (#2) has reached target.
1. Output report of the measurement.

---
***Examples***

1. Off-diagonal TFs of suspension (e.g. longitudinal to pitch) to allow construction of frequency dependent diagonalization filters. We need to measure these with ~few% accuracy in the 0.1-10 Hz band in order to meet the spec of the interferometer angular fluctuations (~10 nrad). There are many suspension with many DOFs and we want to make these measurements in a reasonable time span without saturation of the actuators.

1. Optical Plant parameters: to have an accurate model for optical characterization, FF noise cancellation, and strain calibration. We want to determine efficient ways to get all of these cavity poles, mirror relfectivities, etc.

1. Electronics: for doing the strain calibration as well as generally having good compensation of whitening / dewhitening, we want to make accurate measurements of the analog electronics. Our OptimalTF method should allow us to choose the right excitation to give us sufficient accuracy with low signal levels in a resonable amount of time. By using Fisher Information as a criteria, we can ensure that we have properly computed the minimum coherence/SNR for these measurements.

1. HOM frequency tracking: we use the higher-order transverse modes of the optical cavities to track absorption on the mirror surface. We should be able to write down a requirement for absorption sensitivity and thereby compute what the HOM scan excitation needs to be.

1. ALS Mode scan of arm cavities for absoprtion

1. Butterfly mode tracking of cavity spot positions

---
***Previous Works:***

Wensheng Hua's thesis (http://searchworks.stanford.edu/view/6053231) describes a method of doing "orthogonal" noise drive for MIMO systems. This is *NOT* what we're talking about here. Hua's method involved driving each of the inputs at a different frequency and then sweeping the frequencies so as to be able to measure a different 'row' of the transfer function matrix with each excitation frequency. It speeds up the overall measurement by a factor of N (where N is the number of inputs).

The seismic group also has introduced the use of the "Schroeder Phase" Excitation
(http://dx.doi.org/10.1109/TIT.1970.1054411). This adjusts the phase of each sinusoid in a broadband excitation, so as to minimize the overall peak-to-RMS ratio, but is still *NOT* the optimum waveform. It increases the headroom a little bit, but does not shape the power spectrum of the drive. In principle, this can be incorporated into whatever optimum injection waveform we produce.

---

**Reading List:**

1. 'System ID Excercises', http://www.worldcat.org/title/mastering-system-identification-in-100 exercises/oclc/784883587

1. "Fisher Matrix for Beginners", http://www.physics.ucdavis.edu/~dwittman/Fisher-matrix-guide.pdf

1. "Random Data Analysis", by Bendat and Piersol, http://books.google.com/books/about/Random_Data.html?id=qYSViFRNMlwC

1. "Data Reduction and Error Analysis", by Bevington, http://books.google.com/books/about/Data_reduction_and_error_analysis_for_th.html?id=0poQAQAAIAAJ (this is the basic starting point on error propagation that all physicists must know)

1. "Multivariable System ID for Process Control", Y. Zhu (2001) (has a chapter on excitation waveforms), ISBN: 0080537111

1. Matlab SysID Toolbox, http://www.mathworks.com/products/sysid/index.html

1. Matlab Fisher Matrix Toolbox, http://www.mathworks.com/matlabcentral/fileexchange/20008-fisher-matrix-toolbox-fisher4cast

1. "System Identification: A Frequency Domain Approach", by Rik Pintelon, (cf. Chapter 5; 2nd ed. has Matlab Examples) http://books.google.com/books?id=3lGJWtjGDzsC&lt; (in Caltech Library as ebook: http://ieeexplore.ieee.org/xpl/bkabstractplus.jsp?bkn=6198969)<hr />

---

**Contact People:**

Larry Price (larryp@caltech.edu)

Rana X Adhikari (rana@ligo.caltech.edu)
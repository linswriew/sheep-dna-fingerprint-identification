# Sheep DNA Fingerprint Identification Tool

This project is an open-source sheep DNA fingerprint identification system. It is designed for sheep breed identification, individual identification, and genetic resource management based on core SNP markers.

The tool has been released on GitHub and is freely available for download and use.

Project URL: https://github.com/linswriew/sheep-dna-fingerprint-identification

## Features

- Supports VCF and preprocessed gVCF file upload through a web interface
- Extracts core SNP loci using a predefined SNP panel
- Converts SNP genotypes into a standardized numerical matrix
- Compares test samples with a built-in reference database of Xinjiang sheep breeds
- Provides breed identification results with similarity or confidence scores
- Supports expansion of the reference database with newly uploaded breed resources

## System Workflow

1. Users upload the VCF file or preprocessed gVCF file of the sample to be identified through the web interface.
2. The Flask backend receives the uploaded file, validates its format, saves the file, and creates a task-specific directory.
3. The backend calls `vcftools` to extract target core SNP loci from the uploaded file according to the predefined core SNP panel.
4. The extracted VCF file is parsed, and the genotypes of each core SNP are encoded into a standardized numerical matrix, for example: `0/0 = 0`, `0/1 = 1`, `1/1 = 2`, and missing values are recorded as `NA`.
5. The encoded core SNP vector of the test sample is compared with the built-in reference database of Xinjiang sheep breeds to calculate similarity scores, or it is input into a pretrained machine learning model for breed classification.
6. The system returns the breed identification results, including the predicted breed, similarity or confidence score, number of valid compared SNPs, and ranking of candidate breeds.

## Reference Database Expansion

The system also provides an interface for expanding the reference database with new breeds or genetic resources. Users can upload genomic data with known breed labels. After SNP extraction and genotype encoding, the new data can be added to the reference database, thereby continuously improving the coverage and applicability of the system.

## Input

- VCF files
- Preprocessed gVCF files

## Output

- Predicted sheep breed
- Similarity or confidence score
- Number of valid compared SNPs
- Candidate breed ranking

## License

This project is released as open-source software. Please refer to the `LICENSE` file for details.

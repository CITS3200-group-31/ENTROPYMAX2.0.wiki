# ENTROPYMAX 2.0 - CLI Architecture Assessment & Integration Plan

## Current State Analysis

### Frontend Parameters Available
- Min/Max group range (k-sweep bounds)
- Permutations enable/disable flag
- Row proportions enable/disable flag  
- Input CSV file paths (raw data + GPS coordinates)

## Required CLI Arguments

Based on geological analysis requirements:

### Required Arguments
```bash
--raw-csv PATH          # Path to grain size distribution CSV file
--gps-csv PATH          # Path to GPS coordinates CSV file  
--min-groups N          # Minimum k for clustering (default: 2, range: 2-84)
--max-groups N          # Maximum k for clustering (default: 20, range: 2-84)
--permutations False    # Enable CH permutation testing (default: false), default - count 100
--row-proportions True  # Enable row proportion normalization (default: true)
```

### Optional Arguments
```bash
--seed N               # RNG seed for reproducibility - This probably isn't necessary; the default 42 should be sufficient.
--verbose              # Enable verbose logging - Used to record program operation logs, mainly for programmers to debug themselves.
--help                 # Display usage information
--version              # Display version information
--output               # The CLI should create a .cache folder in the user's default startup directory to directly store parquet and csv files. This option should also be unnecessary. 
--permutations-count N # Number of permutations (default: 100), this probably isn't necessary, check with Back end team.
```

### Complete CLI Interface
```bash
emx_cli --raw-csv <path> --gps-csv <path> --output <path> 
        [--min-groups N] [--max-groups N] 
        [--permutations False/True] [--row-proportion True/False] 
        [--verbose] [--help] [--version]
```

## Architecture Requirements

### Error Handling for CLI

```c
typedef enum {
    EM_SUCCESS = 0,
    EM_ERROR_INVALID_ARGS = 1,      // Invalid CLI arguments
    EM_ERROR_FILE_IO = 2,           // File access/reading errors
    EM_ERROR_DATA_VALIDATION = 3,   // This part has been replaced by Python and is no longer needed.
    EM_ERROR_ALGORITHM = 4,         // Algorithm execution failure
    EM_ERROR_OUTPUT = 5             // Output writing failure
} em_return_code_t;
```

### 3. Data Processing Pipeline
1. Argument Parsing & Validation
2. Data Preprocessing: Combine raw.csv + gps.csv → raw.parquet
3. Algorithm Execution: Entropy analysis with k-sweep
4. Result Output: Write processed.parquet with analysis results

## Final Data Workflow

```mermaid
graph TD
    A[Frontend: User Input] --> B[Frontend: Parameter Collection]
    B --> C[Frontend: File Selection]
    C --> D[Frontend: CLI Command Generation]
    D --> E[CLI: Argument Parsing]
    E --> F[CLI: Parameter Validation]
    F --> G[CLI: Data Preprocessing]
    G --> H[CLI: CSV to Parquet Conversion]
    H --> I[CLI: Data Combination]
    I --> J[CLI: Algorithm Execution]
    J --> K[CLI: K-Sweep Analysis]
    K --> L[CLI: Results Output]
    L --> M[Frontend: Results Visualization]
    
    F --> N[Error: Invalid Parameters]
    G --> O[Error: File I/O Issues]
    J --> P[Error: Algorithm Failure]
    L --> Q[Error: Output Issues]
    
    N --> R[Frontend: Error Display]
    O --> R
    P --> R
    Q --> R
```

## Implementation Priorities

- CLI Enhancement - High Priority
1. [ ] Implement comprehensive argument parsing
2. [ ] Add parameter validation with meaningful error messages
4. [ ] Implement proper error handling and return codes

- Data Pipeline Integration - High Priority
1. [ ] Integrate CSV preprocessing into CLI workflow
2. [ ] Implement unified data processing pipeline
3. [x] Add data validation for CSV format requirements - Already done in front end
4. [ ] Ensure proper parquet I/O handling

- Frontend Integration - Ask Dongkai
1. [ ] Implement frontend CLI command generation
2. [ ] Implement error handling in frontend


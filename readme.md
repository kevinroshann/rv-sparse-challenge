RV-Sparse Coding Challenge
Solution Documentation

Overview

This solution implements sparse_multiply, which converts a dense row-major matrix into CSR format and computes the matrix-vector product y = A × x in a single pass. The function strictly uses caller-provided memory and performs no dynamic allocation.

Function Description

The function scans each row of matrix A. For every non-zero element, it stores the value and its column index in CSR arrays while simultaneously computing the corresponding output value in y.

Approach

Initialize row_ptrs[0] = 0 and a counter nnz = 0

For each row:

	Iterate through all columns
	
	If A[i][j] != 0:
	
		Store value in values[nnz]
		
		Store column index in col_indices[nnz]
		
		Accumulate values[nnz] * x[j] into y[i]
		
		Increment nnz
		
	Set row_ptrs[i + 1] = nnz
	
Return total non-zero count via out_nnz

CSR Representation

values: stores non-zero elements

col_indices: column index for each value

row_ptrs: marks start and end of each row in values

For row i, elements are stored from index row_ptrs[i] to row_ptrs[i+1] - 1.

Complexity

Time: O(rows × cols)

Space: O(nnz), using pre-allocated buffers

Constraints

No dynamic memory allocation inside the function

All buffers are provided by the caller

Compilation

gcc -o run challenge.c -lm

Result

The implementation passes all randomized test cases in the provided harness within the defined numerical tolerance.

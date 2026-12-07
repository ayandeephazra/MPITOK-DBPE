# OpenAI Tiktoken not available on Grace modules, use pip

1. run "source reqmodules.sh" on TAMU-Grace to collect needed prerequisites
2. Or gather following on your system:
	i. tiktoken
	ii. GCC/11.3.0  OpenMPI/4.1.4
	iii. GROMACS/2023.1
3. Use as: "python hf_tokenizers_test.py <path_to_file> <chunk_size_in_tokens>"

# Instructions on how to run mpi_bpe

## Setup

1. Either run "source reqmodules.sh" on Grace or
2. The equivalent of the below on your system

	i. module purge
	ii. module load CUDA/13.0.0
	iii. module load GCC
	iv. module load OpenMPI
	v. nvcc -O3 -std=c++17 --expt-extended-lambda -gencode arch=compute_80,code=sm_80 -Iexternals/cccl/libcudacxx/include -Iexternals/cccl/cub -Iexternals/cccl/thrust -Iexternals/cuCollections/include mpi_bpe.cu -o mpi_bpe -L/sw/eb/sw/OpenMPI/5.0.10-GCC-15.2.0/lib -lmpi

## Running the program

After compilation as above,

run "mpirun -np <number_of_MPI_process_GPUs> ./mpi_bpe <Single_sequence_length> <textfile_to_edit> "

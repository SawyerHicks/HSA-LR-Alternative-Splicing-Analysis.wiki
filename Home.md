# Welcome to the HSA-LR-Alternative-Splicing-Analysis wiki!

### The groups of scripts in this repository are co-dependent and must be organized in the following format and naming conventions:

Project_Directory/
  data_runner_master.sbatch
    HISAT2/
      data_runner_Align.sh 
      BAM2BAI.sbatch
      HISAT2_align.sbatch
      SAM2BAM.sbatch
    PREP-DE/
      data_runner_PREP-DE.sh
      prepDE.py3
      input_list.txt
    RMATS/
      data_runner_rMATS.sh
      ctrl.txt
      affected.txt
      treated.txt
    SPLICING/
      create-two-group-PSI-plots.py
      generate-filter-RMATS-tables.py
      process-RMATS-SE-output.py
      run-gene-count-plots.sbatch
      run-splicing-data-generation.sbatch
      submit-create-two-group-PSI-plots.sbatch
      submit-generate-filter-RMATS-tables.sbatch
      submit-process-RMATS-SE-output.sbatch
    STRINGTIE/
      data_runner_STRINGTIE.sh
      stringtie_assemble_transcripts.sbatch
      stringtie_merge.sbatch
  
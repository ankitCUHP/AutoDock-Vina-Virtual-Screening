# AutoDock Vina Virtual Screening

A tutorial repository for exploring a molecular docking and virtual screening example. It brings together a prepared receptor, a decoy library, Perl scripts, and a saved docking result so readers can see how the pieces fit together.

[Explore the files](#explore-the-files) · [Read the example result](#read-the-example-result) · [Watch the tutorial playlist](https://www.youtube.com/playlist?list=PLsK7GPC_9344mMwuuflQswb-MOsaNxBSB)

## Explore the files

| File | What it contains |
| --- | --- |
| [`1BDL_clean.pdbqt`](1BDL_clean.pdbqt) | Prepared receptor from the 1BDL structure |
| [`hivpr_decoys_2038.mol2`](hivpr_decoys_2038.mol2) | Decoy structures bundled in one MOL2 file |
| [`decoy_divider.pl`](decoy_divider.pl) | Perl script for splitting a multi-molecule MOL2 file |
| [`Vina_VS.pl`](Vina_VS.pl) | Perl script for batch docking |
| [`config`](config) | Docking settings saved with the example |
| [`vina_outSo.pdbqt`](vina_outSo.pdbqt) | Nine predicted poses from a single example run |

## Read the example result

Open the [saved output](vina_outSo.pdbqt) and look for the `MODEL` and `REMARK VINA RESULT` records. Each `MODEL` marks a predicted pose. The corresponding result records the Vina score and RMSD bounds relative to the top-ranked pose.

The top-ranked pose has a reported score of **−6.1 kcal/mol**. This is a docking score from one example run, so use it to understand the output format. Experimental measurements are needed to establish binding affinity.

## References

- [RCSB PDB entry 1BDL](https://www.rcsb.org/structure/1BDL) for the source receptor structure.
- [AutoDock Vina documentation](https://autodock-vina.readthedocs.io/en/latest/) for the docking software.
- [Trott and Olson, 2010](https://doi.org/10.1002/jcc.21334) for the original AutoDock Vina paper.

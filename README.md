## Standard output of IMC data

This README file contains the specifications for the standard output of analysed IMC data as part of the IMMUcan project.
For each sample, a single folder is provided. 
The folder contains the sub-folders `CellTypeValidation`, `img` and `masks` and the files `cell_metadata.csv`, `cell_relationships.csv`, `panel_metadata.csv` and `raw_counts.csv`.
The contents of the individual folder and files are described below.

### Folders

**CellTypeValidation**
The `CellTypeValidation` folder contains individual PNG files that serve the purpose of observing cell phenotyping quality. 
For each detected cell phenotype (B, BnT, CD4, CD8, DC, HLADR, MacCD163, Mural, Neutrophil, NK, pDC, plasma, Treg, Tumor, undefined), each category of marker positivity (cleavedPARP, GrzB, Ki67, PD1) and each spatial domain (CD20 patches, tumor patches) the images display cells of this class outlined on composite images. The channels selected for the generation of composite images depend on the cell phenotype/ctaegory displayed. For example, the B.png image shows all ROIs acquired for this samples where B cells are shown as blue outlines on a composite images visualizing the expression of CD20 in red and CD3 in green.

**img**
This folder contains the multi-channel images - one per acquired region of interest. The filename is made up of the slide identifier and the ROI id. The name matches the `sample_id` entry in the `cell_metadata.csv` file (see below). The images are spillover corrected (see https://bodenmillergroup.github.io/IMCDataAnalysis/spillover-correction.html) and the order of the channels matches the oder in `panel_metadata.csv`. Images are stored as 16-bit TIFF stacks. 

**masks**
Image segmentation has been performed using the Mesmer pre-trained neural network (https://www.nature.com/articles/s41587-021-01094-0) available as part of the steinbock framework (https://bodenmillergroup.github.io/steinbock/latest/cli/segmentation/#deepcell) by using the nuclear/cytoplasmic channels listed in the `deepcell` column in the `panel_metadata.csv` file. Each file contains a single channel in which pixels with the same integer ID mark the spatial region of an individual cell. 0 indicates background. The pixel IDs match the cell IDs in the `ObjectNumber` column of the `cell_metadata.csv` file.

### Files

**cell_metadata.csv**
Thie file contains cell-specific metadata. Each row contains a single cell in the same order as the `raw_counts.csv` file. All cells of an individual sample are contained in this file. The column entries are explained as follows:

* `image`: Image name (with file type extension)	
* `sample_id`: Image name (without file type extension)
* `ObjectNumber`: Cell ID (matched to segmentation masks)
* `Pos_X`: x location of cell centoids (in micro meter)
* `Pos_Y`: y location of cell centoids (in micro meter)	
* `area`: Cell area in square micro meter	
* `major_axis_length`: Major axis lenght in micro meter	
* `minor_axis_length`: Minor axis length in micro meter
* `eccentricity`: Cell eccentricity	
* `width_px`: Image width (in micro meter; 1 pixel = 1 micro meter)	
* `height_px`: Image height (in micro meter; 1 pixel = 1 micro meter) 	
* `acquisition_id`: ROI acquisition ID from the acquisition software	
* `SlideId`: Slide ID	
* `Sample.Type`: Indicator if slide should be used for IF or IMC	
* `Study`: Study ID. **NOTE** this column is not named consistent due to parsing from manifests
* `Pooled`: Are there more than two samples on one slide? (Y = Yes). **NOTE** this column is not named consistent due to parsing from manifests
* `Box.Description`: Are the samples meant for IMC panel 1 or panel 2 staining?	
* `Indication`: Cancer type of the sample	
* `Position`: On which position is the sample located on the slide? 1: closer to the label.	
* `SampleId`: Sample ID	
* `BatchId`: Shippment batch ID. Specific for Zurich data.	
* `SubBatchId`: Each shipment batch is acquired in sub-batches containing 20 slides.	
* `ROI`: ROI ID. Continously labelled from 1 to the number of ROIs acquired per sample.	
* `ROIonSlide`: Numeric identifier of the ROI ID. Similar to `acquisition_id`.
* `ROI_position`: Only available in later samples. Contains the manual annotation on where the ROI was located in the tissue (e.g., TLS, core, etc.). Note: Due to processing errors this information is not consistently available in the metadata. there will however be csv files per batch summarising this information.
* `includeImage`: Logical if the image contains more than 500 cells and if the sample contains more than two ROIs.	
* `flag_no_cells`: Logical indicating if the image contains less than 500 cells.
* `flag_no_ROI`: Logical indicating if the sample contains less than 3 ROIs	
* `flag_total_area`: Logical indicating if the area acquired per image is equal or less than 0.9 mm2	
* `flag_percent_covered`: Logical indicating if less than 25 percent of the image area is covered by cells	
* `small_cell`: All FALSE. Cells smaller than an area of 8 were excluded	
* `celltypes`: Cell phenotype labels. Cell phenotyping was performed by manually gating cell types on 150 images across all cancer indications and training a random forest classifier to predict labels for unlabeled data.	
* `class_prob`: This column exists partially and contains the cell type probability from the classification
* `flag_tumor`: Logical indicating if the image contains less than 10% tumor cells (excluding ROI 4 which contains TLS)	
* `PD1_pos`: Logical indicating if the cell is positive for PD1	
* `Ki67_pos`: Logical indicating if the cell is positive for Ki67		
* `cleavedPARP_pos`: Logical indicating if the cell is positive for cleaved PARP - an apoptosis marker		
* `GrzB_pos`: Logical indicating if the cell is positive for granzyme B		
* `tumor_patches`: Logical indicating if a cell resides in a "tumor patch". These are defined by first finding connected sets (using the provided spatial interaction graph) of at least 25 tumor cells and including cells that sit within 25 micro meter around the detected patches. 	
* `distToCells`: The distance to tumor cells in micro meter. Negative values mean the distance of tumor cells to the nearest non-tumor cell.	
* `CD20_patches`: Character indicating the ID of each detected CD20 patch and NA for all cells not part of a CD20 patch. These are defined by first finding connected sets (using the provided spatial interaction graph) of at least 25 B or BnT cells and expanding the patch by 10 micro meter. This approach will also fill holes within the patch. Can be used as proxy for TLS detection.
* `QC_comments`: This column exists partially and contains comments from QC. The comments are also contained in the KMS and added by Robin Liechti to the individual cohorts as `.txt` files.
* Note: cells with an area of less than 7 pixels have been removed from data.

**cell_relationships.csv**
This file contains an edge list indicating spatial interactions of cells. The edge list is stored as a "direct" graph where each entry stores the edge between a "from" cell and a "to" cell. All edges are duplicated as the graph construction methods produces undirected graph. This means that you will find a entry "12 <--> 37" and "37 <--> 12". The numbers in the from and to columns do NOT indicate the cell ID but the row index of the cell in the `cell_metadata.csv` and the `raw_counts.csv` files. The spatial interaction graph was constructed by expanding cell masks by 4 micro meters (pixels). Overlapping cells are stored as interacting cells.

**panel_metadata.csv**
This file stores metadata regarding the measured proteins. In total 40 markers (38 proteins and 2 channels for DNA intercalators) were measured. The following describes the column entries:

* `channel`: Metal isotope used to tag the antibody	
* `name`: Marker name. This can be used for analysis.	
* `keep`: Indicator if the channel should be analysed. 1 = Yes	
* `ilastik`: Deprecated. Used for initial Ilastik segmentation.	
* `deepcell`: NA: not used for Mesmer/DeepCell segmentation. 1: Nuclear channels for Mesmer/DeepCell segmentation. 2: Cytoplasmic channels used for Mesmer/DeepCell segmentation.	
* `Tube.Number`: Only for internal use.	
* `Target`: Only for internal use.	
* `Antibody.Clone`: Only for internal use.	
* `Stock.Concentration`: Only for internal use.	
* `Final.Concentration...Dilution`: Only for internal use.	
* `uL.to.add`: Only for internal use.	
* `tumorMask`: Deprecated.
* `channel_name`: Only for spillover correction purposes.

**raw_counts.csv**
This file stores the mean pixel intensity per cell (rows) and marker (columns). The counts are NOT transformed. Rows match the rows in `cell_metadata.csv` and columns match the columns in `panel_metadata.csv`.
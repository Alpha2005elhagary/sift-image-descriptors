# SIFT photo analysis

Notebook, Arabic report, talk notes and presentation for the SIFT photo comparison.

## Download all files

One zip with every file: https://gofile.io/d/Oh13UYna

The zip holds:

- SIFT_Photo_Analysis.ipynb - notebook, 19 cells, images inside, no code comments
- SIFT_Photo_Analysis.html - same notebook for the browser
- sift_descriptors_analysis.ipynb - notebook copy used for the run
- sift_compare.py - standalone script, same measures
- Talk_Notebook_Report_AR.pdf / .docx - full Arabic report, 4 pages
- Talk_Notes_Descriptors_AR.pdf / .docx - Arabic talk notes
- Descriptors_Report_EN.pdf / .docx - English report
- Image_Descriptors_Presentation.pptx - 14 slides, English
- index.html - local download page
- README_ar.txt - Arabic read me
- photos/ - 7 photos used in the run
- results/ - match images, CSVs, charts

## Run

1. Move `SIFT_Photo_Analysis.ipynb` to `/home/alpha/data-science`
2. Make a folder `photos` there and put the eight photos in it
3. Run `jupyter notebook`, open the file, choose Run All

Needs: opencv-python, numpy, pandas, matplotlib.
Change `IMAGE_DIR` in the first cell if the photos are elsewhere.

Welcome to the Relational-Network-Generator wiki!

The goal of this project is to ingest a list of trained relational statements and output a list of derived relational statements as well as generate a visualization of the output in graph form. 

The script "relational permutation.R" now(10/17/2021) completes ingestion and outputs an edgelist for standalone use or network visualization in the form of a data table. The input structure is limited. Please read the code comments in the script for directions. 

The script "Network graph visualizer.R" now(10/17/2021) ingests the edgelist table described above and outputs variants of network graphs depending on the filters and network options selected. Please read the code comments in the script for directions.

Next step(s) are to create an RMarkdown webpage that allows users to input their list of relational statements, select their visualization options, and outputs the edge list table and network visualization.
* Initially input and output would likely be in very simple forms like "a<b" or "DkuF."
* Long term goal for the website would be to be able to take human readable input in either simplified (e.g. dog less than cat) or sentence structure (The dog is less than the cat) form and output in kind.
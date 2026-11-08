











**Create a Python script file**





nano violin\_plot.py











import pandas as pd

import matplotlib

matplotlib.use("Agg")

import matplotlib.pyplot as plt

import seaborn as sns





df = pd.read\_csv("BR\_protein\_properties.csv")





df.columns = df.columns.str.strip()

df\["Subcellular Locations"] = (

&nbsp;   df\["Subcellular Locations"]

&nbsp;   .str.strip()

&nbsp;   .str.replace(r"\\s+", " ", regex=True)

)





numeric\_cols = \[

&nbsp;   "Number of Amino Acid",

&nbsp;   "Molecular Weight",

&nbsp;   "Theoretical pI",

&nbsp;   "Instability Index",

&nbsp;   "Aliphatic Index",

&nbsp;   "Grand Average of Hydropathicity"

]

for col in numeric\_cols:

&nbsp;   df\[col] = pd.to\_numeric(df\[col], errors="coerce")





sns.set(style="white", context="paper", font\_scale=1.1)



properties = {

&nbsp;   "Number of Amino Acid": "A",

&nbsp;   "Molecular Weight": "B",

&nbsp;   "Theoretical pI": "C",

&nbsp;   "Instability Index": "D",

&nbsp;   "Aliphatic Index": "E",

&nbsp;   "Grand Average of Hydropathicity": "F"

}



order = \[

&nbsp;   "Cytoplasmic",

&nbsp;   "CytoplasmicMembrane",

&nbsp;   "Extracellular"

]



palette = {

&nbsp;   "Cytoplasmic": "#E6B800",

&nbsp;   "CytoplasmicMembrane": "#1F77B4",

&nbsp;   "Extracellular": "#D62728"

}





fig, axes = plt.subplots(2, 3, figsize=(12, 7))

axes = axes.flatten()



for i, (prop, label) in enumerate(properties.items()):

&nbsp;   sns.violinplot(

&nbsp;       data=df,

&nbsp;       x="Subcellular Locations",

&nbsp;       y=prop,

&nbsp;       hue="Subcellular Locations",

&nbsp;       order=order,

&nbsp;       palette=palette,

&nbsp;       inner="box",

&nbsp;       cut=0,

&nbsp;       legend=False,

&nbsp;       ax=axes\[i]

&nbsp;   )





&nbsp;   means = df.groupby("Subcellular Locations")\[prop].mean()

&nbsp;   for j, loc in enumerate(order):

&nbsp;       if loc in means:

&nbsp;           axes\[i].scatter(j, means\[loc], color="black", s=18, zorder=3)



&nbsp;   axes\[i].set\_title(label, loc="left", fontweight="bold")

&nbsp;   axes\[i].set\_xlabel("")

&nbsp;   axes\[i].set\_ylabel(prop)

&nbsp;   axes\[i].tick\_params(axis="x", rotation=30)



plt.tight\_layout()

plt.savefig("protein\_violin\_plots\_clean.png", dpi=300, bbox\_inches="tight")

plt.savefig("protein\_violin\_plots\_clean.pdf", dpi=300, bbox\_inches="tight")

plt.close()







**Run the script**



python violin\_plot.py
























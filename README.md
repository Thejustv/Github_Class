# Github_Class
Introductory classs for Github
<br>Author
<br>Merlin J Mariya
<br>install.packages("factoextra")
library(factoextra)

# Read data
SA <- read.csv(file.choose())

# Select environmental variables
PCA1 <- SA[, 2:8]
rownames(PCA1) <- SA$Station

# Perform PCA
res.pca <- prcomp(PCA1, scale. = TRUE)

# PCA summary and variance explained
summary(res.pca)

# Scree plot
fviz_eig(res.pca, addlabels = TRUE)

# PCA biplot
fviz_pca_biplot(res.pca,
                repel = TRUE,
                col.ind = "blue",
                col.var = "red")

# Individual plot (sampling stations)
fviz_pca_ind(res.pca, repel = TRUE)

# Variable plot
fviz_pca_var(res.pca, repel = TRUE)

# PCA scores
PCA_scores <- as.data.frame(res.pca$x)
PCA_scores$Station <- rownames(PCA_scores)

# PCA loadings
PCA_loadings <- as.data.frame(res.pca$rotation)

# Save results
write.csv(PCA_scores, "PCA_Scores.csv", row.names = FALSE)
write.csv(PCA_loadings, "PCA_Loadings.csv")




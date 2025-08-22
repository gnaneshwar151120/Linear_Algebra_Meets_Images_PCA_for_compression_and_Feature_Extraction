# 📸 Linear Algebra Meets Images: PCA for Compression & Feature Extraction  

This project explores how **Linear Algebra** concepts — particularly **Principal Component Analysis (PCA)** — can be applied to images for compression and feature extraction. It’s part of my **Mathematics for Machine Learning** journey, where I bring theory into practice.  

---

## 🚀 Project Overview  
- **Goal:** Use PCA and linear algebra techniques to reduce image dimensionality while preserving as much information as possible.  
- **Approach:**  
  - Treat an image as a matrix of pixel values.  
  - Apply PCA using **eigenvectors, eigenvalues, and covariance matrices**.  
  - Reconstruct the image using a limited number of principal components (k).  
  - Compare results visually and quantitatively (via explained variance and reconstruction error).  
- **Bonus Experiments:** Linear transformations (brightness, contrast, sepia filters) to see matrix operations in action.  

---

## 🔑 Key Learnings  
- **Eigenvectors & Eigenvalues** reveal the most important directions of variation in image data.  
- **Covariance Matrix** captures pixel relationships and underpins PCA.  
- With just **50 principal components**, ~90% of the variance can be retained — huge compression with little loss in quality.  
- Linear algebra concepts become much clearer when applied visually to images.  

---

## 📊 Results  

- **Original vs Reconstructed Images**  
  - With **5 PCs** → recognizable but blurry.  
  - With **50 PCs** → almost indistinguishable from the original.  
  - With **100 PCs** → near-perfect reconstruction.  

- **Explained Variance Curve**  
  - Shows how quickly the first few components capture most of the image’s variance.  

---

## 🛠️ Tech Stack  
- **Python**  
- **NumPy** – linear algebra routines  
- **Matplotlib** – visualizations  
- **Pillow / OpenCV** – image handling  

---

---

## 📚 References & Inspirations  
- [3Blue1Brown YouTube Channel](https://www.youtube.com/@3blue1brown) – intuitive visual explanations  
- [NumPy Linear Algebra Documentation](https://numpy.org/devdocs/reference/routines.linalg.html)  
- [Luis Serrano](https://www.linkedin.com/in/luisgserrano/) & [Andrew Ng](https://www.linkedin.com/in/andrewyng/) – excellent ML/math teaching  

---

## 🌟 Next Steps  
- Extend PCA experiments to color images.  
- Compare PCA with other dimensionality reduction techniques.  
- Explore applications in **face recognition** and **image classification**.  
- Continue math journey → Calculus → Probability & Statistics → Machine Learning models.  

---

## 🤝 Contributing  
Feedback and suggestions are welcome! Feel free to fork, open issues, or share ideas for extending this project.  

---

## 📧 Connect  
I regularly share my learning journey and projects on [LinkedIn](https://www.linkedin.com/in/gnaneshwar151120). Let’s connect and discuss!  

---

✨ *“The math isn’t just theory — it’s the language that transforms data into insights.”*  


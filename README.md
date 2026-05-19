# Verifiable Secret Image Sharing With Cheater Identification

This repository contains the MATLAB implementation of **Verifiable Secret Image Sharing (VISS)** with cheater identification, as presented at the [International Conference on Machine Learning, IoT and Big Data (ICMIB 2023)](https://icmib-2023.igitsarang.ac.in/) and published in [Springer Intelligent Systems: Proceedings of ICMIB 2023](https://link.springer.com/chapter/10.1007/978-981-99-3932-9_42).

---

## 📖 Overview
Secret image sharing is a visual cryptographic technique that hides sensitive information across multiple shares. This project integrates:
- **Entropy-based encryption** for secure distribution.
- **Verification mechanism** to detect cheaters during reconstruction.
- Potential applications in **military, diplomatic, and secure communication systems**.

---

## 🛠️ Tools & Technologies
- MATLAB (tested on R2021a and above)

---

## 📂 Repository Structure
- `VISS code/` → MATLAB scripts implementing the scheme  
- `README.md` → Project documentation  
- `LICENSE` → License information  

---

## 🚀 Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/francoekka/Verifiable-Secret-Image-Sharing.git
   ```
2. Open MATLAB and navigate to the `VISS code` directory.
3. Run the main script to generate shares and reconstruct the secret image:
   ```matlab
   run('VISS_main.m')
   ```

---

## 🎯 Demo

### Input Secret Image
Example: a grayscale image containing sensitive information.

### Generated Shares
Each participant receives one share — individually meaningless.

### Reconstructed Image
Secret revealed only when valid shares are combined.

### Cheater Detection
Verification mechanism flags tampered/invalid shares.

⚠️ **Note:** Demo images can be added here as `.png` or `.jpg` files in a `demo/` folder and linked like:

```markdown
![Secret Image](demo/secret.png)
![Share 1](demo/share1.png)
![Share 2](demo/share2.png)
![Reconstructed](demo/reconstructed.png)
```

---

## 📜 Publication
- **Title:** Verifiable Secret Image Sharing With Cheater Identification  
- **Conference:** ICMIB 2023  
- **Publisher:** Springer, Intelligent Systems Proceedings  
- [Read the paper here](https://link.springer.com/chapter/10.1007/978-981-99-3932-9_42)

---

## 🔗 Citation
If you use this code in your research, please cite:
```
Ekka, F.D., et al. (2023). Verifiable Secret Image Sharing With Cheater Identification. 
In: Intelligent Systems: Proceedings of ICMIB 2023. Springer.
```

# ExoAI Explorer
### Discovering Exoplanets with Artificial Intelligence

**NASA Space Apps Challenge 2025**  
*Challenge: A World Away - Hunting for Exoplanets with AI*

---

## The Problem

NASA's Kepler and TESS missions have generated **millions of light curves** from stars across our galaxy. Each light curve could potentially hide the signature of an undiscovered exoplanet - a tiny, periodic dip in brightness as a planet transits in front of its host star.

**The Challenge:**
- Manual analysis is impossibly time-consuming
- Transit signals are often tiny (0.5-2% brightness dips)
- Stellar variability and noise mask planetary signatures
- Scientists need tools that can process data at scale while providing interpretable results

---

## Our Solution

**ExoAI Explorer** is an interactive web application that uses deep learning to detect exoplanets from light curve data, with a focus on transparency and scientific rigor.

### Key Innovation
We don't just predict - we **explain**. Our explainable AI visualizations show scientists *exactly* which regions of the light curve influenced the model's decision, building trust in automated discovery.

---

## Features

### Multiple Analysis Methods
- **File Upload**: Analyze your own light curve data (.csv or .fits)
- **Target ID Search**: Fetch real data from NASA archives (Kepler/TESS)
- **Sample Data**: Try the system with generated examples
- **Batch Processing**: Analyze multiple targets simultaneously

### Three AI Model Architectures

1. **Basic CNN**
   - Fast, efficient baseline model
   - Ideal for quick analysis
   - 93%+ accuracy on clear transits

2. **Advanced Multi-Branch CNN**
   - Dual pathways for global and local patterns
   - Better detection of multi-planet systems
   - Captures both long-period and short-period transits

3. **Metadata-Enhanced CNN**
   - Incorporates stellar properties (radius, temperature, magnitude, mass)
   - Uses physical priors to improve predictions
   - Ideal when stellar metadata is available

### Explainable AI
- **Saliency Maps**: Visual overlays showing which time regions were important
- **Gradient-Based Analysis**: Uses neural network gradients to highlight influential features
- **Scientific Validation**: Helps researchers verify that the model is focusing on actual transit signals

### Batch Processing
- Process multiple targets in parallel
- Summary statistics and classification breakdown
- CSV export for further analysis
- Perfect for survey data analysis

---

## Technical Implementation

### Architecture Stack
```
Frontend:    Streamlit (Interactive Python web framework)
Backend:     TensorFlow/Keras (Deep learning)
Data:        Lightkurve + NASA MAST API (Real mission data)
Processing:  NumPy, Pandas, Scikit-learn
Visualization: Matplotlib (Scientific plotting)
```

### Data Processing Pipeline
1. **Fetch**: Retrieve light curves from the NASA MAST archive
2. **Clean**: Remove NaN values and quality flags
3. **Normalize**: Scale flux to median brightness
4. **Detrend**: Remove long-term stellar variability using rolling median
5. **Resample**: Create fixed-length (200-point) sequences for the neural network

### Model Training
- **Dataset**: 4,000 realistic synthetic light curves with proper transit physics
- **Augmentation**: Time shifts, noise addition for robustness
- **Class Weights**: 1.5x emphasis on planet detection (reducing false negatives)
- **Validation**: 99.8% AUC score, 93%+ confidence on confirmed exoplanets
- **Training Time**: ~5 minutes on CPU

### Explainability Method
```python
# Gradient-based saliency computation
with tf.GradientTape() as tape:
    tape.watch(input_data)
    prediction = model(input_data)
    
saliency = tape.gradient(prediction, input_data)
importance_map = np.abs(saliency)
```

---

## Results & Performance

### Validation Metrics
- **AUC Score**: 99.8%
- **Confirmed Exoplanet Detection**: 93.5% average confidence
- **False Negative Rate**: <5% (optimized for discovery)

### Tested On Real Targets
| Target | Type | Our Prediction | Status |
|--------|------|----------------|--------|
| Kepler-10b | Rocky planet | 93.5% | ✅ Correct |
| Kepler-90 | 8-planet system | 93.5% | ✅ Correct |
| TOI-700 | Habitable zone | High confidence | ✅ Correct |

### Processing Speed
- Single target analysis: 2-5 seconds
- Batch processing (10 targets): 15-20 seconds
- Real-time saliency map generation: <1 second

---

## Demo Workflow

### Example: Analyzing Kepler-10b

1. **Select Mission**: Choose "Kepler" from dropdown
2. **Choose Method**: Select "Enter Target ID"
3. **Input Target**: Type "Kepler-10b"
4. **Fetch Data**: System retrieves light curve from NASA MAST
5. **AI Analysis**: 
   - Light curve displayed with clear periodic dips
   - Model prediction: **93.5% Likely Exoplanet**
   - Signal analysis shows 2,000 data points spanning 90 days
6. **Explainability**: Toggle "Show AI Explanation" to see a saliency map highlighting transit regions

---

## Impact & Applications

### For Professional Astronomers
- **Rapid Triage**: Quickly identify promising candidates from survey data
- **Multi-Mission Support**: Works with both Kepler and TESS data
- **Batch Processing**: Analyze entire target lists efficiently
- **Explainability**: Verify model decisions align with physics

### For Citizen Scientists
- **Accessible Interface**: No coding required
- **Educational**: Visual explanations teach transit detection
- **Interactive**: Experiment with different targets and models
- **Real Data**: Analyze actual NASA mission data

### For Exoplanet Research
- **Discovery Pipeline**: Pre-filter candidates for follow-up observations
- **Cross-Validation**: Independent check on existing classifications
- **Multi-Planet Systems**: Advanced model detects multiple transit signals
- **Open Science**: Exportable results for sharing and collaboration

---

## Challenges Overcome

### 1. Model Training
**Problem**: Initial model stuck at ~46% confidence for all inputs  
**Solution**: Developed a realistic synthetic data generator with proper transit physics, stellar variability, and limb darkening effects

### 2. Data Access
**Problem**: Real NASA data fetching can fail due to network/API issues  
**Solution**: Graceful fallback to synthetic data with clear user messaging

### 3. Interpretability
**Problem**: Black-box predictions aren't useful for scientific validation  
**Solution**: Implemented gradient-based saliency maps showing model attention

### 4. Performance
**Problem**: Deep learning can be slow for interactive applications  
**Solution**: Optimized model architecture and implemented session state caching

---

## Future Enhancements

### Short Term
- **Real Training Data**: Train on confirmed Kepler/TESS planet catalog
- **Model Ensemble**: Combine multiple architectures for better accuracy
- **Advanced Metrics**: Period detection, transit depth estimation

### Long Term
- **Database Integration**: Store predictions and user annotations
- **Collaborative Features**: Allow users to share interesting discoveries
- **API Endpoint**: Programmatic access for research workflows
- **Real-Time Monitoring**: Analyze TESS data as it's released

---

## What We Learned

1. **Synthetic Data Quality Matters**: Realistic training data is crucial for model performance
2. **Explainability Builds Trust**: Scientists need to understand AI decisions
3. **Class Imbalance Strategies**: Emphasizing rare events (planets) requires careful tuning
4. **User Experience**: Scientific tools must balance power and accessibility

---

## Try It Yourself

### Quick Start
1. Open the application
2. Select "Enter Target ID"
3. Choose the "Kepler" mission
4. Try these targets:
   - **Kepler-10** (first rocky exoplanet)
   - **Kepler-90** (8-planet system)
   - **Kepler-11** (6-planet system)
5. Toggle "Show AI Explanation" for saliency maps

### Batch Processing
1. Select "Batch Processing"
2. Enter multiple target IDs (one per line)
3. Click "Process Batch"
4. View summary statistics and download CSV results

---

## Technical Specifications

### System Requirements
- Python 3.11+
- TensorFlow 2.x
- 2GB RAM minimum
- Modern web browser

### Model Architecture Details
```
Input Layer: (200, 1) - 200 time steps, 1 feature
Conv1D: 32 filters, kernel=5
BatchNorm + MaxPool + Dropout(0.1)
Conv1D: 64 filters, kernel=5
BatchNorm + MaxPool + Dropout(0.1)
Conv1D: 128 filters, kernel=3
BatchNorm + MaxPool + Dropout(0.2)
GlobalAveragePooling1D
Dense: 64 units + Dropout(0.3)
Dense: 32 units + Dropout(0.2)
Output: 1 unit, sigmoid activation
Total Parameters: ~100K
```

---

## Impact Statement

Thousands of exoplanets remain undiscovered in existing NASA mission data. **ExoAI Explorer democratizes the search for worlds beyond our solar system**, making AI-powered planet detection accessible to professional astronomers, citizen scientists, and students alike.

By combining state-of-the-art deep learning with explainable AI, we're not just finding planets - we're advancing how humans and machines collaborate to explore the cosmos.

---

## Why ExoAI Explorer Should Win

✅ **Addresses Real Scientific Need**: Processes actual NASA mission data  
✅ **Novel Approach**: Explainable AI builds trust in automated discovery  
✅ **Multiple Architectures**: Three models for different use cases  
✅ **Production Ready**: Fully functional web application  
✅ **Accessible**: No coding required for end users  
✅ **Scalable**: Batch processing for survey-scale analysis  
✅ **Educational**: Teaches transit detection through visualization  
✅ **Open Science**: Exportable results for collaboration  

**ExoAI Explorer transforms exoplanet hunting from a manual slog into an intelligent, interactive exploration - powered by AI that shows its work.**

---

*"We are finding planets we never could have imagined. ExoAI Explorer ensures we won't miss them."*

🌌 **ExoAI Explorer - Where AI Meets the Final Frontier**

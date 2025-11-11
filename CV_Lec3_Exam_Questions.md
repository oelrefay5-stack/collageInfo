# أسئلة امتحان - المحاضرة الثالثة: Image Filtering and Edge Detection

## السؤال الأول: Image Filtering Basics
**اشرح الفرق بين Linear Filtering و Non-linear Filtering مع ذكر مثال لكل نوع.**

**الإجابة النموذجية:**
- **Linear Filtering**: العملية تكون خطية (مثل Convolution)، حيث يتم ضرب قيم البكسلات في معاملات الـ kernel وجمعها. مثال: Gaussian Filter, Mean Filter
- **Non-linear Filtering**: العملية غير خطية، مثل أخذ الـ median أو max/min. مثال: Median Filter (يستخدم لإزالة Salt & Pepper noise)

---

## السؤال الثاني: Convolution Operation
**ما هي خطوات تطبيق Convolution على صورة؟ وما الفرق بين Convolution و Correlation؟**

**الإجابة النموذجية:**
خطوات Convolution:
1. قلب الـ kernel أفقياً وعمودياً (flip 180°)
2. تحريك الـ kernel على الصورة
3. ضرب القيم المتقابلة وجمعها
4. وضع الناتج في موضع المركز

**الفرق:**
- **Convolution**: يتم قلب الـ kernel قبل التطبيق
- **Correlation**: لا يتم قلب الـ kernel (direct multiplication)

---

## السؤال الثالث: Gaussian Filter
**لماذا يُستخدم Gaussian Filter في معالجة الصور؟ وما هي خصائصه الرئيسية؟**

**الإجابة النموذجية:**
- يستخدم لـ **Smoothing/Blurring** وإزالة الـ noise
- يعطي أوزان أكبر للبكسلات القريبة من المركز
- يعتمد على معامل σ (sigma) الذي يتحكم في درجة الـ blur
- كلما زاد σ، زاد التمويه
- Kernel size عادة = 2×⌈3σ⌉ + 1

---

## السؤال الرابع: Edge Detection Importance
**ما أهمية Edge Detection في Computer Vision؟ اذكر 3 تطبيقات عملية.**

**الإجابة النموذجية:**
الأهمية:
- الـ Edges تحتوي على معلومات مهمة عن شكل الأجسام
- تقلل كمية البيانات مع الحفاظ على المعلومات الهامة

التطبيقات:
1. Object Recognition
2. Image Segmentation
3. 3D Reconstruction
4. Medical Imaging

---

## السؤال الخامس: Gradient-based Edge Detection
**اشرح كيف يتم استخدام Image Gradient في كشف الحواف.**

**الإجابة النموذجية:**
- الـ Gradient يقيس معدل التغير في شدة الإضاءة
- يتم حساب المشتقة الأولى في اتجاه x و y:
  - ∂f/∂x و ∂f/∂y
- **Gradient Magnitude**: √(gx² + gy²)
- **Gradient Direction**: θ = arctan(gy/gx)
- الحواف تكون في المناطق ذات Gradient عالي

---

## السؤال السادس: Sobel Operator
**اكتب Sobel kernels لاتجاهي x و y، واشرح كيف تعمل.**

**الإجابة النموذجية:**
```
Sobel X:                Sobel Y:
[-1  0  +1]            [-1  -2  -1]
[-2  0  +2]            [ 0   0   0]
[-1  0  +1]            [+1  +2  +1]
```

- Sobel X يكشف الحواف الرأسية (vertical edges)
- Sobel Y يكشف الحواف الأفقية (horizontal edges)
- يجمع بين Smoothing (Gaussian) و Differentiation
- أكثر مقاومة للـ noise من Simple gradient

---

## السؤال السابع: Prewitt vs Sobel
**ما الفرق بين Prewitt Operator و Sobel Operator؟**

**الإجابة النموذجية:**
```
Prewitt X:              Sobel X:
[-1  0  +1]            [-1  0  +1]
[-1  0  +1]            [-2  0  +2]
[-1  0  +1]            [-1  0  +1]
```

- **Prewitt**: يعطي أوزان متساوية (1,1,1)
- **Sobel**: يعطي وزن أكبر للصف/العمود الأوسط (1,2,1)
- Sobel أفضل في تقليل الـ noise
- Sobel أكثر استخداماً في التطبيقات العملية

---

## السؤال الثامن: Canny Edge Detector - Steps
**اذكر الخطوات الخمس لـ Canny Edge Detection Algorithm بالترتيب.**

**الإجابة النموذجية:**
1. **Noise Reduction**: تطبيق Gaussian Filter
2. **Gradient Calculation**: حساب Gradient magnitude و direction باستخدام Sobel
3. **Non-Maximum Suppression**: إزالة البكسلات التي ليست maximum في اتجاه الـ gradient
4. **Double Thresholding**: تصنيف الحواف إلى Strong, Weak, Non-edges
5. **Edge Tracking by Hysteresis**: ربط الـ weak edges بالـ strong edges

---

## السؤال التاسع: Non-Maximum Suppression
**ما الهدف من Non-Maximum Suppression في Canny Edge Detector؟ وكيف تعمل؟**

**الإجابة النموذجية:**
**الهدف**: الحصول على حواف رفيعة (thin edges) بسمك بكسل واحد

**الطريقة:**
1. لكل بكسل، نحدد اتجاه الـ gradient
2. نقارن قيمة الـ gradient مع الجيران في نفس الاتجاه
3. إذا كانت القيمة ليست maximum، نضعها = 0
4. نحتفظ فقط بالـ local maxima في اتجاه الـ gradient

---

## السؤال العاشر: Hysteresis Thresholding
**اشرح مفهوم Hysteresis Thresholding في Canny. لماذا نستخدم threshold واحد بدلاً من اثنين؟**

**الإجابة النموذجية:**
نستخدم **thresholdين** (High و Low):
- **High Threshold**: للحواف القوية (Strong edges) - نتأكد أنها حواف حقيقية
- **Low Threshold**: للحواف الضعيفة (Weak edges) - قد تكون حواف أو noise

**Edge Tracking:**
- نبدأ من Strong edges
- نتبع الـ weak edges المتصلة بها
- نرفض الـ weak edges غير المتصلة

**الفائدة**: تقليل الـ false edges مع الحفاظ على استمرارية الحواف

---

## السؤال الحادي عشر: Laplacian Operator
**ما هو Laplacian Operator؟ وما الفرق بينه وبين Gradient-based methods؟**

**الإجابة النموذجية:**
- **Laplacian**: المشتقة الثانية (Second derivative)
- الصيغة: ∇²f = ∂²f/∂x² + ∂²f/∂y²

**Laplacian Kernel:**
```
[ 0  -1   0]
[-1   4  -1]
[ 0  -1   0]
```

**الفرق:**
- Gradient (First derivative): يكشف التغير في الشدة
- Laplacian (Second derivative): يكشف Zero-crossings (نقاط تغير الإشارة)
- Laplacian حساس جداً للـ noise
- Laplacian لا يعطي اتجاه الحافة

---

## السؤال الثاني عشر: Laplacian of Gaussian (LoG)
**لماذا نستخدم Laplacian of Gaussian بدلاً من Laplacian مباشرة؟**

**الإجابة النموذجية:**
- Laplacian وحده **حساس جداً للـ noise**
- نطبق Gaussian smoothing أولاً لتقليل الـ noise
- ثم نطبق Laplacian

**الميزة:**
- يمكن دمج العمليتين في kernel واحد
- LoG = Gaussian ⊗ Laplacian
- يعطي نتائج أفضل مع الصور المشوشة

**Mexican Hat Filter**: شكل LoG kernel يشبه القبعة المكسيكية

---

## السؤال الثالث عشر: Difference of Gaussians (DoG)
**ما هو Difference of Gaussians؟ ولماذا يُستخدم كبديل لـ LoG؟**

**الإجابة النموذجية:**
- **DoG**: الفرق بين صورتين تم تطبيق Gaussian بـ σ مختلفة عليهما
- DoG(x,y) = G(x,y,σ₁) - G(x,y,σ₂)

**الفوائد:**
- **أسرع في الحساب** من LoG
- تقريب جيد لـ LoG
- يُستخدم في SIFT algorithm
- أقل تعقيداً حسابياً

---

## السؤال الرابع عشر: Noise Types and Filters
**اذكر نوعين من الـ noise في الصور، والـ filter المناسب لكل نوع.**

**الإجابة النموذجية:**

1. **Gaussian Noise**:
   - توزيع طبيعي للقيم العشوائية
   - **الحل**: Gaussian Filter أو Mean Filter

2. **Salt & Pepper Noise**:
   - بكسلات عشوائية بيضاء (255) أو سودة (0)
   - **الحل**: Median Filter (أفضل من Mean)

3. **Impulse Noise**:
   - قيم عشوائية متطرفة
   - **الحل**: Median Filter

---

## السؤال الخامس عشر: Practical Comparison
**قارن بين Sobel, Prewitt, Canny من حيث:**
- **الدقة**
- **السرعة**
- **مقاومة الـ Noise**
- **متى نستخدم كل واحد؟**

**الإجابة النموذجية:**

| المعيار | Sobel | Prewitt | Canny |
|---------|-------|---------|-------|
| **الدقة** | متوسطة | متوسطة | عالية جداً |
| **السرعة** | سريع | سريع | بطيء نسبياً |
| **مقاومة Noise** | جيدة | متوسطة | ممتازة |
| **سمك الحواف** | سميكة | سميكة | رفيعة (1 pixel) |

**متى نستخدم:**
- **Sobel/Prewitt**: تطبيقات Real-time، عندما السرعة مهمة
- **Canny**: عندما نحتاج دقة عالية، في التطبيقات الحرجة
- **Canny**: الأفضل للصور المشوشة

---

## ملاحظات مهمة للامتحان:

### المفاهيم الأساسية:
✓ Convolution vs Correlation  
✓ Linear vs Non-linear filtering  
✓ First derivative (Gradient) vs Second derivative (Laplacian)  
✓ Gaussian smoothing وأهميته  

### الخوارزميات المهمة:
✓ Sobel Operator (الـ kernels)  
✓ Canny Edge Detector (الخطوات الخمس)  
✓ LoG و DoG  

### التطبيقات العملية:
✓ متى نستخدم كل filter  
✓ كيف نختار parameters (σ, threshold)  
✓ Trade-offs بين السرعة والدقة  

---

**بالتوفيق في الامتحان! 🎓**

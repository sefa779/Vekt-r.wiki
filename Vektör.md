[Skaler ve vektörel] kavramlarını tanımlarken de ifade ettiğimiz gibi fizikte yalnızca sayılara değil, aynı zamanda onlara fiziksel anlam katan niceliklere de bakarız. Sıcaklık gibi skaler bir niceliği 32°C ile ifade ederken, hız gibi vektörel bir niceliğe ise 50 km/sa demenin yanında bir de ek olarak yön belirterek kullanırız. Yani vektörler, hem büyüklükleri hem de yönleri olan fiziksel nicelikleri ifade etmek için kullandığımız bir araçtır.

Bu yazıda iki farklı çarpma tanımını göreceksiniz ve bu, muhtemelen size biraz tuhaf gelecek. Örneğin şu zamana kadar "A çarpı B" ile "B çarpı A"'nın aynı sonucu verdiğini bir mutlak gibi kafanıza yerleştirdiniz; fakat vektör matematiğinde bu, biraz daha farklı bir anlam ifade eder ve her zaman doğru olmayabilir. Bu nedenle skaler çarpım ve vektörel çarpım konularındaki bazı tanımlar size tuhaf gelebilir, neden böyle şeylerden bahsediliyor diye düşünebilirsiniz. Lakin bunun nedenlerini konuya girdikçe daha iyi anlayacaksınız. Bu ayrımı anlamak oldukça elzemdir.

Koordinat Sistemleri
Yön kavramı işin içerisine dahil olduğundan, iyi tanımlamalar yapabilmek için koordinat sistemlerine ihtiyacımız var. Hiç kuşkusuz ilk akla gelen kartezyen koordinat sistemleridir. Burada bir noktayı, karşılık geldiği x ve y değerleri ile (x,y)\text{(x,y)}(x,y) şeklinde ifade ederiz.

Fakat her ne kadar göze çok basit görünse de fizikte kartezyen koordinatları seçmek çoğunlukla baş ağrıtır. Onun yerine, yaptığımız bir takım fiziksel işlemleri kolaylaştıran temellere sahip kutupsal koordinat sistemlerini kullanacağız. Elbette durumdan duruma, bunları değiştirmenizde ya da birbiri arasında dönüştürmenizde bir sakınca yoktur.

Kutupsal koordinat sisteminde, orijinden ilgili noktaya olan uzaklık r ile gösterilir. Genellikle de pozitif x-ekseninden saat yönünün tersinde ölçülen θ\text{θ}θ ("teta") açısı buna eşlik eder. Dolayısıyla kutupsal koordinatlarda (r,θ)\text{(r,θ)}(r,θ) gösterimine sahip oluruz. Elbette kartezyen koordinatlar olan (x,y)\text{(x,y)}(x,y)'den, kutupsal koordinatlar olan (r,θ)\text{(r,θ)}(r,θ)'ya dönüşüm yapabiliriz.

x=rcos⁡θy=rsin⁡θ\Large x=r\cos{\theta} \newline y=r\sin{\theta}x=rcosθ
y=rsinθ

Bu eşitlik hiç kuşkusuz trigonometrinin en temel tanımlarından gelmektedir. Bunları kolaylıkla bulabileceğiniz için, en azından bir kere kendinizin bulmasını tavsiye etmek durumundayız.

eza θ\text{θ}θ açısının tanjant değeri de aşağıdaki gibi ifade edilir.

tan⁡θ=y/x\Large \tan{\theta}=y/xtanθ=y/x

Pisagor bağıntısından yola çıkarak ilgili r\text{r}r değerimizi de aşağıdaki gibi tanımlarız:

r=x2+y2\Large r=\sqrt{x^2+y^2}r= 
x 
2
 +y 
2
 
​
 

Vektör Nedir?
Vektör, büyüklüğü (ya da uzunluğu) ve yönü olan geometrik bir niceliktir. Kimi zaman geometrik vektör, uzaysal vektör veya Öklidyen vektör de denilir. En basit tabiriyle, yön kavramı eklenmiş skaler nicelik gibi düşünebilirsiniz. Vektörleri ifade ederken, onları diğerlerinden ayırmak için genellikle iki temel yöntemden biri kullanılır. Örneğin bir A\text{A}A vektörünü ifade etmek istiyorsak ya kalın harflerle A\bold{A}A yazarız ya da A⃗\vec{A} 
A
  şeklinde üzerinde bir ok işaretiyle gösteririz.
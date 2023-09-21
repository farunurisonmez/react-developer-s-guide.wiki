Bu üç arayüz (interface), TypeScript dili kullanılarak bir yazılım projesinde farklı bileşenler arasında bir bağlantı oluşturmak için kullanılmasi icin ornek olarak olusturulmustur. Üç arayüzün nasıl ilişkilendirildiğini açıklayan bir yazılım dili ve nesne yönelimli programlama perspektifinde bir açıklama.

```mermaid
flowchart TD
    INavigations --> IDrawers
    IDrawers --> IAppLeftDrawerNavigation
    INavigations --> IAppLeftDrawerNavigation
```

```mermaid
flowchart TD
    INavigations --> IDrawers
    IDrawers --> IAppLeftDrawerNavigation
    INavigations --> IAppLeftDrawerNavigation
    IDrawers --> IOtsBottomDrawerNavigationInterface
    IDrawers --> IOtsLeftDrawerNavigationInterface
```


INavigations Arayüzü:

Bu arayüz, gezinme ile ilgili temel özellikleri tanımlar. Bu özellikleri uygulayan sınıflar, temel gezinme davranışını sağlar.

IDrawers Arayüzü:

IDrawers arayüzü, bir çekmece (drawer) bileşeninin özelliklerini tanımlar. Çekmece, genellikle bir açma/durma durumunu (isOpen) ve çekmeceyi kapatmak için kullanılabilecek bir fonksiyonu (onClose) içerir. Bu arayüz, gezinme özelliklerini de içerir çünkü çekmeceler, genellikle gezinme menülerini içerir.

IAppLeftDrawerNavigation Arayüzü:

Bu arayüz, sol çekmeceyi temsil eden bir bileşenin özelliklerini tanımlar. Sol çekmece, genellikle gezinme menüsünü içerir (bu nedenle INavigations arayüzünü uygular) ve açma/durma durumunu yönetir (bu nedenle IDrawers arayüzünü uygular).

Bu açıklamalar, her bir arayüzün neyi temsil ettiğini ve nasıl birbirleriyle ilişkilendirildiğini açıklar. Ayrıca, daha fazla bilgi için TypeScript belgesini incelemeyi önerdiğiniz referans linki de verilmiştir:

[TypeScript Handbook - Extending Types](https://www.typescriptlang.org/docs/handbook/2/objects.html?#extending-types)

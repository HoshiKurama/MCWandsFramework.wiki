NOTE: Before beginning this section, be sure you have already looked at the README.md!
## Kotlin Developer Instructions
Kotlin users have first-class support with MCWandsFramework! Furthermore, by using Kotlin you also gain access to extra framework features only supported with Kotlin! However, Kotlin users also have extra work to do before they can begin coding new wands.

##







## Registration
MCWandsFramework provides service through the ServicesManager API. Wand registration should only occur during or after onEnable is called. All registration must be performed on the main thread. Depending on the language used, registration can occur in the following ways:

Kotlin
```kotlin
// Nullable MCWands service acquired
val mcWandsService: MCWandsService? = Bukkit.getServicesManager().getRegistration(MCWandsService::class.java)?.provider  
 
// Wand code may be defined at registration...
mcWandsService?.registerWandKotlin("WandName") { params, contexts ->  
    /* Your code here! */
}

// ...or it may be first assigned to a variable!
val wandCode = KotlinWandFunction { params, contexts ->    
    /* You code here */  
}  
mcWandsService?.registerWandKotlin("WandNameHere", wandCode)
```
Java
```java
// Wands can be registered the classic way:  
RegisteredServiceProvider<MCWandsService> rsp = Bukkit.getServicesManager().getRegistration(MCWandsService.class);  
  
if (rsp != null) {  
    MCWandsService mcWandsService = rsp.getProvider();  
    // Wand code may be defined at registration...  
    mcWandsService.registerWandJava("WandNameHere", params -> {
        /* Your code here */
    });  

    // ...or it may be first assigned to a variable!  
    Consumer<WandData> wandCode = params -> {
        /* Your code here */
    };  
    mcWandsService.registerWandJava("WandNameHere", wandCode);  
}  


// Java optionals can be used instead to replace all above:  
Optional.ofNullable(Bukkit.getServicesManager().getRegistration(MCWandsService.class))
        .map(RegisteredServiceProvider::getProvider)  
        .ifPresent( service -> {  
            service.registerWandJava("WandNameHere", params -> {  
                /* Your code here */ 
            });  
        });
```
NOTE: Please make sure to list MCWandsFramework as a dependency in your plugin.yml!
### Example Code:
Kotlin
```kotlin
import com.hoshikurama.github.mcwandsframework.MCWandsService  
import org.bukkit.Bukkit  
import org.bukkit.plugin.java.JavaPlugin  
  
class TestWand : JavaPlugin() {  
  
    override fun onEnable() {  
        Bukkit.getServicesManager().getRegistration(MCWandsService::class.java)  
            ?.provider  
            ?.run {
                registerWandKotlin("Fire", FireWand)
                registerWandKotlin("Name") { params,_ -> 
                    params.player.sendMessage("Your name is: ${params.player.name}!") 
                }
            }
    }  
}
```
Java
```java
import com.hoshikurama.github.mcwandsframework.MCWandsService;  
import org.bukkit.Bukkit;  
import org.bukkit.plugin.RegisteredServiceProvider;  
import org.bukkit.plugin.java.JavaPlugin;  
  
import java.util.Optional;  
  
public class TestWand extends JavaPlugin {

    @Override  
    public void onEnable() {
    
        Optional.ofNullable(Bukkit.getServicesManager().getRegistration(MCWandsService.class))
                .map(RegisteredServiceProvider::getProvider)  
                .ifPresent( service -> {  
                    service.registerWandJava("Fire", fireWand);
                    service.registerWandJava("Name", params -> {
                        Player player = params.getPlayer();
                        player.sendMessage("Your name is: " + player.getName() + "!");
                    });
                });
    
    }  
}
```
# Function Parameter Information
Java users and Kotlin users alike have access to a wand parameter object when defining the wand behaviour function. This object contains the following properties:

| Property | Description |
| --- | --- |
| player | Player using wand |
| cooldown | Specialty cooldown value on wand |
| intensity | Multi-purpose value representing the strength of the specialty action |
| range | Multi-purpose value representing the range of the specialty action |
# Kotlin
MCwandsFramework was written in Kotlin. Kotlin users will have a more seamless experience when developing extra wands. However, Kotlin users also have access to coroutines. MCWandsFramework utilizes the MCCoroutines library.  

If you're unaware of what coroutines are or don't want to use them, don't worry! They're not required to use, so feel free to write your code as usual. For those who do desire to use coroutines, the SAM interface, KotlinWandFunction, 


If you're unaware of what coroutines are or don't want to use them, don't worry! They're not required to use, so feel free to write your code as usual. For those who do desire to use coroutines, the SAM (functional) interface KotlinWandFunction used to register Kotlin wands has a parameter for the wand data and a parameter for the . This interface is furthermore a suspend function. All wands begin execution on a coroutine working in the main thread.


```kotlin

```

**IMPORTANT INFORMATION:** Kotlin users, please do **NOT** shade the following dependencies into your custom wand Jar:
* MCCoroutines
* Kotlin coroutine library
* Kotlin standard library

These are provided during runtime by the framework. Shading any of these dependencies in or allowing Spigot/Paper to download these libraries for your custom wands will cause a ClassLoader exception. Any dependencies aside from these are okay to shade into your Jar.

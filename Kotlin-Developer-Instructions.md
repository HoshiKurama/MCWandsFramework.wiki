NOTE: Before beginning this section, be sure you have already looked at the README.md!

Kotlin users have first-class support with MCWandsFramework! Furthermore, by using Kotlin you also gain access to extra framework features only supported with Kotlin! However, Kotlin users also have extra work to do before they can begin coding new wands.

# Gradle:
Kotlin users will need to do a bit more work to set up their project.

To get the API ready for use:
1. Download the API jar file. This can be found in the releases section with every x.0.0 release. The release title will also mention the API.
2. Drag the API jar into the root project.

build.gradle.kts:  
```kotlin
// NOTE: This file does not include code already expected to be here
plugins {
    id("com.github.johnrengelman.shadow") version "7.0.0"  // ShadowJar for relocating package names and references
    application                                            // Required for ShadowJar
    java
}

application {
    mainClass.set("same_as_plugin.yml")        // CHANGE THIS
}

repositories {
    mavenCentral()       // Maven Central is the only required repository (excluding paper/spigot/etc API)
}

dependencies {
    compileOnly(files("Name_Of_API_JAR.jar"))                                    // Dependency for API jar placed in the root project
    compileOnly("org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm:1.5.0")       // Dependency for coroutines (OPTIONAL)
}

tasks {
    shadowJar {
        dependencies {
            /* If you are using any other include statements, this line is not necessary. It is ONLY necessary if you lack any other include statements.
               This prevents ShadowJar from shading in all dependencies, which would result in a linkage violation. */
            include(dependency("Placeholder::"))
        }

        /* These rename all matching qualifiers on the left to the qualifier on the right. This is very important so your custom wands use the classes 
           and libraries shaded into the framework. */
        relocate("kotlin", "com.github.hoshikurama.mcwandsframework.shaded.kotlin")
        relocate("kotlinx.coroutines", "com.github.hoshikurama.mcwandsframework.shaded.kotlinx.coroutines")
        relocate("com.github.shynixn.mccoroutine", "com.github.hoshikurama.mcwandsframework.shaded.com.github.shynixn.mccoroutine")
    }
}
```
You're now ready to create custom wands!

# Registration
Service is provided via the ServicesManager API. Wand registration should only occur during or after #onEnable() is called and inside the main thread.
```kotlin
val wandsService: MCWandsService? = Bukkit.getServicesManager().getRegistration(MCWandsService::class.java)?.provider 
```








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

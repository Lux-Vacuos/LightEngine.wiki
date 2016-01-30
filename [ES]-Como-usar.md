# Usando Infinity

Como primer paso debemos crear un proyecto nuevo en el IDE que prefiramos, descargamos la ultima version de Infinity, 
en el proyecto creamos una carpeta llamada "libs", dentro de ella colocaremos el contenido de Infinity. Agregamos los ".jars" al path.

# Creando el Main

Creamos una nueva clase que contendra el main, tiene que quedar de esta manera:

```java
public static void main(String[] args) {
	new Infinity(new Demo()); // Aqui le pasamos el estado inicial al motor
}
```

# Estado Inicial

Infinity requiere que se le asigne un estado inicial para poder ejectuar, un ejemplo:

```java

import net.guerra24.infinity.client.core.GlobalStates;
import net.guerra24.infinity.client.core.Infinity;
import net.guerra24.infinity.client.core.InfinityVariables;
import net.guerra24.infinity.client.core.State;
import net.guerra24.infinity.client.graphics.VectorsRendering;
import net.guerra24.infinity.client.input.Keyboard;
import net.guerra24.infinity.client.resources.GameResources;
import net.guerra24.infinity.client.world.entities.PlayerCamera;

public class Demo implements State { // Implementamos State

	public Demo() {
		InfinityVariables.WIDTH = 854; // Resolucion vertical
		InfinityVariables.HEIGHT = 480; // Resolucion horizontal
	}

	@Override
	public void init(GameResources gm) {
	//Esto es llamado al cargar Infinity
	}

	@Override
	public void render(Infinity infinity, GlobalStates states, float alpha) { // Nos pasa la instancia de Infinity, la informacion de estados y el alpha
		GameResources gm = infinity.getGameResources(); // Obtenemos GameResources 
		gm.getRenderer().prepare(); // Limpiamos la pantalla
		gm.getDisplay().beingNVGFrame(); // Iniciamos el render de vectores
		VectorsRendering.renderText("Test Text", "Roboto-Regular", 10, 10, 20,
				VectorsRendering.rgba(255, 255, 255, 255, VectorsRendering.colorA),
				VectorsRendering.rgba(255, 255, 255, 255, VectorsRendering.colorB)); // Renderizamos un texto en pantalla
		gm.getDisplay().endNVGFrame(); // Terminamos el render de vectores
	}

	@Override
	public void update(Infinity infinity, GlobalStates states, float delta) {// Nos pasa la instancia de infinity, la informacion de estados y el delta
		GameResources gm = infinity.getGameResources();	// Obtenemos GameResources
		((PlayerCamera) gm.getCamera()).update(delta, gm); // Actualizamos la camara
		gm.getPhysicsEngine().update(delta); // Actualizamos las entidades
		while (Keyboard.next()) {
			if (Keyboard.isKeyDown(Keyboard.KEY_ESCAPE)) { // Si se preciona ESC se detiene el loop y termina la ejecucion
				states.loop = false;
			}
		}
	}
}
```

Esto contiene la clase basica para ejecutar. Si queremos acceder a informacion general podemos usar la clase "Infinity Variables" que almacena las varaibles globales y la configuracion grafica.

# Un ejemplo completo

Este es un ejemplo funcional que incluye un pequeño mapa y algunos objetos.

```java

import static org.lwjgl.opengl.GL11.GL_DEPTH_COMPONENT;
import static org.lwjgl.opengl.GL11.GL_FLOAT;
import static org.lwjgl.opengl.GL11.glReadPixels;

import java.nio.FloatBuffer;
import java.util.ArrayList;
import java.util.List;

import org.lwjgl.BufferUtils;

import net.guerra24.infinity.client.core.GlobalStates;
import net.guerra24.infinity.client.core.Infinity;
import net.guerra24.infinity.client.core.InfinityVariables;
import net.guerra24.infinity.client.core.State;
import net.guerra24.infinity.client.graphics.VectorsRendering;
import net.guerra24.infinity.client.input.Keyboard;
import net.guerra24.infinity.client.particle.ParticleMaster;
import net.guerra24.infinity.client.particle.ParticleSystem;
import net.guerra24.infinity.client.particle.ParticleTexture;
import net.guerra24.infinity.client.resources.GameResources;
import net.guerra24.infinity.client.resources.models.Tessellator;
import net.guerra24.infinity.client.resources.models.TessellatorTextureAtlas;
import net.guerra24.infinity.client.resources.models.WaterTile;
import net.guerra24.infinity.client.world.entities.PlayerCamera;
import net.guerra24.infinity.universal.util.vector.Vector2f;
import net.guerra24.infinity.universal.util.vector.Vector3f;

public class Demo implements State {
	private Tessellator tess; // Tessellator
	private List<WaterTile> waters; // Lista de modelos de agua
	private ParticleTexture fireTexture; // Particula de fuego
	private ParticleSystem particleSystem; // Sistema de particulas
	
	public Demo() {
		// Resolucion
		InfinityVariables.WIDTH = 854; 
		InfinityVariables.HEIGHT = 480;
	}

	@Override
	public void init(GameResources gm) {
		waters = new ArrayList<WaterTile>(); // Creamos nuestra lista para el agua
		int tex = gm.getLoader().loadTextureEntity("TestGrid"); // Cargamos la texture de prueba
		int normal = gm.getLoader().loadTextureEntity("TestGrid_normal"); // Cargamos la textura de prueba en normal
		TessellatorTextureAtlas tessAtlas = new TessellatorTextureAtlas(256, 256, 256, tex); // Creamos un TessellatorTextureAtlas usando la textura previamente cargada
		tessAtlas.registerTextureCoords("None", new Vector2f(256, 256));// Registramos las texture coords
		for (int x = 0; x < 5; x++) {
			for (int z = 0; z < 5; z++) {
				waters.add(new WaterTile(x + 2, z + 2, 1.1f));//Generamos un grupo de agua
			}
		}
		tess = new Tessellator(gm); // Creamos el tessellator

		// Generamos el modelo usando el tessellator
		tess.begin(tex, normal, tex);
		for (int x = 0; x < 16; x++) {
			for (int z = 0; z < 16; z++) {
				tess.generateCube(x, 0, z, 1, true, true, false, false, false, false, tessAtlas, "None");
			}
		}
		for (int z = 0; z < 16; z++) {
			for (int y = 0; y < 16; y++) {
				tess.generateCube(-1, y + 1, z, 1, false, false, true, false, false, false, tessAtlas, "None");
			}
		}
		tess.end();
		fireTexture = new ParticleTexture(gm.getLoader().loadTextureParticle("fire0"), 4); // Creamos una textura para particulas
		particleSystem = new ParticleSystem(fireTexture, 100, 1, 0, 10, 10); // Creamos el sistema de particulas usando la particula de fuego
	}

	@Override
	public void render(Infinity infinity, GlobalStates states, float alpha) {
		GameResources gm = infinity.getGameResources();
		gm.getSun_Camera().setPosition(gm.getCamera().getPosition()); // Actualizamos la posicion del sol
		gm.getFrustum().calculateFrustum(gm.getMasterShadowRenderer().getProjectionMatrix(), gm.getSun_Camera()); // Actualizamos el frustum con la camara del sol
		if (InfinityVariables.useShadows) { // Comprobamos si se van a usar sombra
			gm.getMasterShadowRenderer().being(); // Empezamos el render de sombras
			gm.getRenderer().prepare(); // Limpieza
			gm.getMasterShadowRenderer().renderEntity(gm.getPhysicsEngine().getEntities(), gm); // Renderizar entidades
			tess.drawShadow(gm.getSun_Camera()); // Renderizamos el tessellator previamente creado
			gm.getMasterShadowRenderer().end();// Terminamos el render
		}
		gm.getFrustum().calculateFrustum(gm.getRenderer().getProjectionMatrix(), gm.getCamera()); // Actualizamos el frustum con la camara del personaje
		gm.getRenderer().prepare();//Limpiamos

		gm.getDeferredShadingRenderer().getPost_fbo().begin(); // Iniciamos el DeferredShading
		gm.getRenderer().prepare();// Limpiamos
		gm.getSkyboxRenderer().render(InfinityVariables.RED, InfinityVariables.GREEN, InfinityVariables.BLUE, alpha, gm);// Renderizamos skybox
		tess.draw(gm);// Renderizamos el tessellator
		FloatBuffer p = BufferUtils.createFloatBuffer(1);
		glReadPixels(gm.getDisplay().getDisplayWidth() / 2, gm.getDisplay().getDisplayHeight() / 2, 1, 1, GL_DEPTH_COMPONENT, GL_FLOAT, p); // Obtenemos el Depth del centro de la pantalla
		gm.getCamera().depth = p.get(0);
		gm.getRenderer().renderEntity(gm.getPhysicsEngine().getEntities(), gm); // Renderizamos entidades
		gm.getDeferredShadingRenderer().getPost_fbo().end(); // Terminamos el Deferred Shading

		gm.getRenderer().prepare(); // Limpiamos
		gm.getDeferredShadingRenderer().render(gm); // Renderizamos la imagen final
		ParticleMaster.getInstance().render(gm.getCamera(), gm.getRenderer().getProjectionMatrix()); // Renderizamos las particulas
		gm.getDisplay().beingNVGFrame(); // Iniciamos renderizado de vectores
		VectorsRendering.renderText("Test Text", "Roboto-Regular", 10, 10, 20,
				VectorsRendering.rgba(255, 255, 255, 255, VectorsRendering.colorA),
				VectorsRendering.rgba(255, 255, 255, 255, VectorsRendering.colorB)); // Renderizamos texto
		gm.getDisplay().endNVGFrame(); // Terminamos el render de vectores
	}

	@Override
	public void update(Infinity infinity, GlobalStates states, float delta) {
		GameResources gm = infinity.getGameResources();
		((PlayerCamera) gm.getCamera()).update(delta, gm); // Actualizamos la camara

		gm.getPhysicsEngine().update(delta); // Actualizamos entidades
		particleSystem.generateParticles(new Vector3f(5, 5, 5), delta); // generamos particulas 

		gm.update(gm.getSkyboxRenderer().update(delta)); // Actualizamos el ciclo dia/noche
		gm.getRenderer().getWaterRenderer().update(delta); // Actualizamos el agua
		ParticleMaster.getInstance().update(delta, gm.getCamera()); // Actualizamos particulas
		while (Keyboard.next()) {
			if (Keyboard.isKeyDown(Keyboard.KEY_ESCAPE)) { // Cerramos la ejecucion
				states.loop = false;
			}
		}
	}
}
```

# Habilitando efectos graficos

Para habilitar efectos graficos es muy simple, basta con cambiar los booleans que se encuentran en "InfinityVariables". Esto se debe hacer en el constructor del estado principal.

```java
InfinityVariables.useDOF = true;
InfinityVariables.useFXAA = true;
InfinityVariables.useMotionBlur = true;
InfinityVariables.useParallax = true;
InfinityVariables.useReflections = true;
InfinityVariables.useShadows = true;
InfinityVariables.useVolumetricLight = true;
```

# Assets

Los assets tienen que ser almacenados junto al ".jar" del proyecto, de otra manera no seran cargados.

- /assets
- /assets/fonts // TTF Fonts
- /assets/models // OBJ Models
- /assets/shaders // Shaders personalizados
- /assets/sounds // Sonidos
- /assets/textures // Texturas
- /assets/textures/entity // Texturas de entidades
- /assets/textures/menu // Texturas de menus
- /assets/textures/particles // Texturas de particulas
- /assets/textures/skybox // Texturas de Skybox
- /assets/textures/skybox/day // Texturas de Skybox Dia
- /assets/textures/skybox/night // Texturas de Skybox Noche


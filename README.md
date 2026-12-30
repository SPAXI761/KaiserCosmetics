pluginManagement { repositories { maven { url = 'https://maven.fabricmc.net/' }; gradlePluginPortal() } }
rootProject.name = 'kaiser-cosmetics'

distributionUrl=https\://services.gradle.org/distributions/gradle-9.2.0-bin.zip

package de.kaiser;

import com.mojang.blaze3d.vertex.PoseStack;
import com.mojang.blaze3d.vertex.VertexConsumer;
import com.mojang.math.Axis;
import net.fabricmc.fabric.api.client.rendering.v1.world.WorldRenderContext;
import net.minecraft.client.Minecraft;
import net.minecraft.client.model.player.PlayerModel;
import net.minecraft.client.model.geom.ModelLayers;
import net.minecraft.client.renderer.LightTexture;
import net.minecraft.client.renderer.MultiBufferSource;
import net.minecraft.client.renderer.rendertype.RenderTypes;
import net.minecraft.client.renderer.texture.OverlayTexture;
import net.minecraft.world.entity.player.PlayerSkin;
import net.minecraft.world.entity.player.PlayerModelType;
import net.minecraft.world.item.component.ResolvableProfile;
import net.minecraft.util.Mth;
import net.minecraft.world.phys.Vec3;
import org.joml.Matrix4f;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class Renderer {
    private static final Map<String, PlayerSkin> SKINS = new ConcurrentHashMap<>();
    private static final Set<String> ASKED = ConcurrentHashMap.newKeySet();
    private static PlayerModel wide, slim;

    public static void render(WorldRenderContext ctx) {
        Minecraft mc = Minecraft.getInstance();
        if (mc.player == null || mc.level == null) return;
        PoseStack pose = ctx.matrices();
        MultiBufferSource buf = ctx.consumers();
        float pt = mc.getDeltaTracker().getGameTimeDeltaPartialTick(true);
        float time = (mc.level.getGameTime() % 24000) + pt;
        Vec3 cam = mc.gameRenderer.getMainCamera().position();
        Vec3 p = mc.player.getPosition(pt).subtract(cam);
        boolean thirdPerson = mc.gameRenderer.getMainCamera().isDetached();

        pose.pushPose();
        pose.translate(p.x, p.y, p.z);

        if (Config.data.dragon && !mc.player.isInvisible()) {
            pose.pushPose();
            pose.mulPose(Axis.YP.rotationDegrees(time * 3));
            pose.translate(1.6, 3.0 + Mth.sin(time * 0.1f) * 0.2, 0);
            creature(pose, buf, time, 0xFF5B1FA6, 0xFFB45CFF, true);
            pose.popPose();
        }

        pose.mulPose(Axis.YP.rotationDegrees(-Mth.rotLerp(pt, mc.player.yBodyRotO, mc.player.yBodyRot)));
        double[][] at = {{0.36, 1.42, 0}, {-0.36, 1.42, 0}, {0, 1.95, 0}, {-0.42, 0.72, 0.15}, {0.3, 0.3, 0.1}, {0, 2.5, 0}};
        for (var entry : Config.data.players.entrySet()) {
            int s = entry.getKey();
            if (s < 0 || s >= at.length || mc.player.isInvisible() || (!thirdPerson && s != 5)) continue;
            PlayerSkin skin = skin(entry.getValue());
            if (skin == null) continue;
            pose.pushPose();
            pose.translate(at[s][0], at[s][1] + (s == 5 ? Mth.sin(time * 0.15f) * 0.15 : 0), at[s][2]);
            mini(pose, buf, skin, 0.25f);
            pose.popPose();
        }
        pose.popPose();

        KillEffects.render(pose, buf, cam, pt);
    }

    private static PlayerSkin skin(String name) {
        if (ASKED.add(name)) {
            Minecraft mc = Minecraft.getInstance();
            ResolvableProfile.createUnresolved(name)
                .resolveProfile(mc.services().profileResolver())
                .thenComposeAsync(profile -> mc.getSkinManager().get(profile), mc)
                .thenAccept(found -> found.ifPresent(s -> SKINS.put(name, s)));
        }
        return SKINS.get(name);
    }

    static void mini(PoseStack pose, MultiBufferSource buf, PlayerSkin skin, float scale) {
        if (wide == null) {
            var models = Minecraft.getInstance().getEntityModels();
            wide = new PlayerModel(models.bakeLayer(ModelLayers.PLAYER), false);
            slim = new PlayerModel(models.bakeLayer(ModelLayers.PLAYER_SLIM), true);
        }
        PlayerModel model = skin.model() == PlayerModelType.SLIM ? slim : wide;
        pose.pushPose();
        pose.scale(scale, scale, scale);
        pose.mulPose(Axis.YP.rotationDegrees(180));
        pose.scale(-1, -1, 1);
        pose.translate(0, -1.501, 0);
        model.renderToBuffer(pose, buf.getBuffer(RenderTypes.entityTranslucent(skin.body().texturePath())),
            LightTexture.FULL_BRIGHT, OverlayTexture.NO_OVERLAY);
        pose.popPose();
    }

    /** Drache oder Vogel aus Blöcken, Blickrichtung +Z. */
    static void creature(PoseStack pose, MultiBufferSource buf, float time, int main, int accent, boolean dragon) {
        VertexConsumer vc = buf.getBuffer(RenderTypes.debugQuads());
        box(pose, vc, 0, 0, 0, 0.3f, 0.24f, 0.6f, main);
        box(pose, vc, 0, 0.16f, 0.38f, 0.16f, 0.16f, 0.26f, main);
        box(pose, vc, 0, 0.24f, 0.60f, 0.26f, 0.2f, 0.28f, main);
        for (int side = -1; side <= 1; side += 2) {
            box(pose, vc, side * 0.135f, 0.28f, 0.66f, 0.02f, 0.05f, 0.05f, 0xFFFFE14D);
            if (dragon) box(pose, vc, side * 0.08f, 0.40f, 0.52f, 0.05f, 0.14f, 0.05f, 0xFFEDE6D0);
            pose.pushPose();
            pose.translate(side * 0.15f, 0.08f, 0);
            pose.mulPose(Axis.ZP.rotationDegrees(side * Mth.sin(time * 0.35f) * 35));
            box(pose, vc, side * 0.3f, 0, 0.05f, 0.6f, 0.04f, 0.34f, accent);
            box(pose, vc, side * 0.76f, 0, -0.02f, 0.34f, 0.03f, 0.24f, main);
            pose.popPose();
        }
        if (!dragon) box(pose, vc, 0, 0.21f, 0.79f, 0.08f, 0.08f, 0.12f, 0xFFFFB020);
        for (int i = 0; i < (dragon ? 5 : 2); i++) {
            float s = 0.16f - i * 0.025f;
            box(pose, vc, Mth.sin(time * 0.2f - i) * 0.04f * i, 0, -0.38f - i * 0.17f, s, s, 0.19f, i % 2 == 0 ? main : accent);
        }
    }

    /** Farbiger Quader um den Mittelpunkt (x, y, z), mit einfacher Schattierung. */
    static void box(PoseStack pose, VertexConsumer vc, float x, float y, float z, float w, float h, float d, int color) {
        Matrix4f m = pose.last().pose();
        float a = x - w / 2, b = y - h / 2, c = z - d / 2, e = x + w / 2, f = y + h / 2, g = z + d / 2;
        quad(m, vc, shade(color, 1f), a, f, c, a, f, g, e, f, g, e, f, c);
        quad(m, vc, shade(color, .5f), a, b, c, e, b, c, e, b, g, a, b, g);
        quad(m, vc, shade(color, .8f), a, b, g, e, b, g, e, f, g, a, f, g);
        quad(m, vc, shade(color, .8f), a, b, c, a, f, c, e, f, c, e, b, c);
        quad(m, vc, shade(color, .65f), a, b, c, a, b, g, a, f, g, a, f, c);
        quad(m, vc, shade(color, .65f), e, b, c, e, f, c, e, f, g, e, b, g);
    }

    private static int shade(int c, float f) {
        return (c & 0xFF000000) | (int) ((c >> 16 & 255) * f) << 16 | (int) ((c >> 8 & 255) * f) << 8 | (int) ((c & 255) * f);
    }

    static void quad(Matrix4f m, VertexConsumer vc, int color, float... v) {
        for (int i = 0; i < 12; i += 3) vc.addVertex(m, v[i], v[i + 1], v[i + 2]).setColor(color);
    }
}

package de.kaiser;

import com.mojang.blaze3d.vertex.PoseStack;
import com.mojang.math.Axis;
import net.minecraft.client.Minecraft;
import net.minecraft.client.player.AbstractClientPlayer;
import net.minecraft.client.renderer.MultiBufferSource;
import net.minecraft.client.renderer.rendertype.RenderTypes;
import net.minecraft.world.entity.player.PlayerSkin;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.core.particles.ColorParticleOption;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.phys.Vec3;
import java.util.*;

public class KillEffects {
    private static final Map<LivingEntity, Long> HITS = new HashMap<>();
    private static final List<Effect> ACTIVE = new ArrayList<>();

    private static class Effect {
        Vec3 pos; int type, age; PlayerSkin skin;
    }

    static void hit(LivingEntity e) {
        HITS.put(e, System.currentTimeMillis());
    }

    static void tick(Minecraft mc) {
        if (mc.level == null) { HITS.clear(); ACTIVE.clear(); return; }
        if (mc.isPaused()) return;
        var it = HITS.entrySet().iterator();
        while (it.hasNext()) {
            var entry = it.next();
            LivingEntity e = entry.getKey();
            if (System.currentTimeMillis() - entry.getValue() > 5000) it.remove();
            else if (e.isDeadOrDying()) {
                PlayerSkin skin = e instanceof AbstractClientPlayer pl ? pl.getSkin() : null;
                if (Config.data.effect == 1) e.setInvisible(true);
                start(mc, e.position(), skin);
                it.remove();
            }
        }
        ACTIVE.removeIf(fx -> ++fx.age > (fx.type == 1 ? 80 : 30));
    }

    static void preview() {
        Minecraft mc = Minecraft.getInstance();
        Vec3 look = Vec3.directionFromRotation(0, mc.player.getYRot());
        start(mc, mc.player.position().add(look.scale(4)), mc.player.getSkin());
    }

    private static void start(Minecraft mc, Vec3 pos, PlayerSkin skin) {
        if (Config.data.effect == 0) return;
        Effect fx = new Effect();
        fx.pos = pos; fx.type = Config.data.effect; fx.skin = skin;
        ACTIVE.add(fx);
        if (fx.type == 2) {
            var r = mc.level.random;
            for (int i = 0; i < 120; i++) {
                mc.level.addParticle(ParticleTypes.TOTEM_OF_UNDYING, pos.x, pos.y + 1, pos.z,
                    r.nextGaussian() * 0.3, r.nextGaussian() * 0.3 + 0.2, r.nextGaussian() * 0.3);
            }
            mc.level.addParticle(ColorParticleOption.create(ParticleTypes.FLASH, 0xFFFFE066), pos.x, pos.y + 1, pos.z, 0, 0, 0);
            mc.level.playLocalSound(pos.x, pos.y, pos.z, SoundEvents.TOTEM_USE, mc.player.getSoundSource(), 1, 1, false);
        }
    }

    static void render(PoseStack pose, MultiBufferSource buf, Vec3 cam, float pt) {
        for (Effect fx : ACTIVE) {
            float t = fx.age + pt;
            pose.pushPose();
            pose.translate(fx.pos.x - cam.x, fx.pos.y - cam.y, fx.pos.z - cam.z);
            if (fx.type == 1) {
                // Erst Sturzflug (0-20), dann wegtragen
                float up = t < 20 ? (20 - t) * 0.3f : (t - 20) * (t - 20) * 0.004f;
                pose.translate(0, up, (t - 20) * 0.12f);
                pose.pushPose();
                pose.translate(0, 2.4, 0);
                pose.scale(1.8f, 1.8f, 1.8f);
                Renderer.creature(pose, buf, t * 1.3f, 0xFF4A2C17, 0xFF8B5A2B, false);
                pose.popPose();
                if (t >= 20) {
                    if (fx.skin != null) Renderer.mini(pose, buf, fx.skin, 0.9f);
                    else Renderer.box(pose, buf.getBuffer(RenderTypes.debugQuads()), 0, 1.2f, 0, 0.5f, 1.2f, 0.3f, 0xA0E8F4FF);
                }
            } else {
                float size = 0.2f + t * 0.03f;
                int alpha = (int) Math.max(0, 200 * (1 - t / 30f));
                var vc = buf.getBuffer(RenderTypes.lightning());
                for (int i = 0; i < 6; i++) {
                    pose.pushPose();
                    pose.mulPose(Axis.YP.rotationDegrees(i * 30 + t * 8));
                    Renderer.quad(pose.last().pose(), vc, alpha << 24 | 0xFFE066,
                        -size, 0, 0, size, 0, 0, size * 0.2f, 6, 0, -size * 0.2f, 6, 0);
                    Renderer.quad(pose.last().pose(), vc, alpha << 24 | 0xFFE066,
                        -size * 0.2f, 6, 0, size * 0.2f, 6, 0, size, 0, 0, -size, 0, 0);
                    pose.popPose();
                }
            }
            pose.popPose();
        }
    }
}

package de.kaiser;

import net.minecraft.client.gui.GuiGraphics;
import net.minecraft.client.gui.components.Button;
import net.minecraft.client.gui.components.EditBox;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.network.chat.Component;

public class MenuScreen extends Screen {
    private boolean kills = false;
    private int slot = 0;
    private EditBox name;
    private String status = "";

    public MenuScreen() { super(Component.literal("Kaiser Cosmetics")); }

    @Override
    protected void init() {
        int x = width / 2 - 100, y = height / 2 - 90;
        button("✦ Cosmetics", x, y + 24, 98, () -> { kills = false; rebuildWidgets(); });
        button("⚔ Kill-Effekte", x + 102, y + 24, 98, () -> { kills = true; rebuildWidgets(); });
        if (kills) {
            button("Effekt: " + Config.EFFECTS[Config.data.effect], x, y + 60, 200, () -> {
                Config.data.effect = (Config.data.effect + 1) % Config.EFFECTS.length;
                Config.save(); rebuildWidgets();
            });
            button("Vorschau vor mir", x, y + 84, 200, () -> { onClose(); KillEffects.preview(); });
            return;
        }
        button("Drache: " + (Config.data.dragon ? "AN" : "AUS"), x, y + 52, 200, () -> {
            Config.data.dragon = !Config.data.dragon;
            Config.save(); rebuildWidgets();
        });
        name = new EditBox(font, x, y + 82, 200, 20, Component.literal("Spielername"));
        name.setMaxLength(16);
        name.setHint(Component.literal("Spielername eingeben..."));
        addRenderableWidget(name);
        button("Platz: " + Config.SLOTS[slot], x, y + 106, 200, () -> {
            String typed = name.getValue();
            slot = (slot + 1) % Config.SLOTS.length;
            rebuildWidgets();
            name.setValue(typed);
        });
        button("Hinzufügen", x, y + 130, 98, () -> {
            String n = name.getValue().trim();
            if (!n.matches("[A-Za-z0-9_]{1,16}")) { status = "Ungültiger Name"; return; }
            Config.data.players.put(slot, n);
            Config.save();
            status = n + " → " + Config.SLOTS[slot];
        });
        button("Platz leeren", x + 102, y + 130, 98, () -> {
            Config.data.players.remove(slot);
            Config.save();
            status = "Geleert";
        });
    }

    private void button(String text, int x, int y, int w, Runnable action) {
        addRenderableWidget(Button.builder(Component.literal(text), b -> action.run()).bounds(x, y, w, 20).build());
    }

    @Override
    public void renderBackground(GuiGraphics g, int mx, int my, float pt) {
        int x = width / 2 - 112, y = height / 2 - 100;
        g.fillGradient(0, 0, width, height, 0x90000000, 0xC0100020);
        g.fill(x - 2, y - 2, x + 226, y + 182, 0xFFFFC83D);
        g.fillGradient(x, y, x + 224, y + 180, 0xF01C1030, 0xF00A0812);
    }

    @Override
    public void render(GuiGraphics g, int mx, int my, float pt) {
        super.render(g, mx, my, pt);
        g.drawCenteredString(font, "♛ KAISER COSMETICS ♛", width / 2, height / 2 - 90, 0xFFFFC83D);
        g.drawCenteredString(font, status, width / 2, height / 2 + 66, 0xFFCCCCCC);
    }

    @Override
    public boolean isPauseScreen() { return false; }
}

package de.kaiser;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.fabricmc.fabric.api.client.rendering.v1.world.WorldRenderEvents;
import net.fabricmc.fabric.api.event.player.AttackEntityCallback;
import net.minecraft.client.KeyMapping;
import net.minecraft.resources.Identifier;
import net.minecraft.world.InteractionResult;
import net.minecraft.world.entity.LivingEntity;
import org.lwjgl.glfw.GLFW;

public class KaiserMod implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        KeyMapping key = KeyBindingHelper.registerKeyBinding(
            new KeyMapping("key.kaisercosmetics.menu", GLFW.GLFW_KEY_TAB,
                KeyMapping.Category.register(Identifier.fromNamespaceAndPath("kaisercosmetics", "main"))));

        ClientTickEvents.END_CLIENT_TICK.register(mc -> {
            while (key.consumeClick()) mc.setScreen(new MenuScreen());
            KillEffects.tick(mc);
        });

        AttackEntityCallback.EVENT.register((player, level, hand, entity, hit) -> {
            if (level.isClientSide() && entity instanceof LivingEntity living) KillEffects.hit(living);
            return InteractionResult.PASS;
        });

        WorldRenderEvents.AFTER_ENTITIES.register(Renderer::render);
    }
}

package de.kaiser;

import com.google.gson.Gson;
import net.fabricmc.loader.api.FabricLoader;
import java.nio.file.*;
import java.util.*;

public class Config {
    public static final String[] SLOTS = {"Linke Schulter", "Rechte Schulter", "Kopf", "Hand", "Bein", "Fliegt über dir"};
    public static final String[] EFFECTS = {"Aus", "Greifvogel", "Totem-Leuchten"};
    public boolean dragon = true;
    public int effect = 1;
    public Map<Integer, String> players = new HashMap<>();

    public static Config data = load();

    private static Path file() { return FabricLoader.getInstance().getConfigDir().resolve("kaisercosmetics.json"); }

    private static Config load() {
        try {
            Config c = new Gson().fromJson(Files.readString(file()), Config.class);
            if (c != null) return c;
        } catch (Exception ignored) { }
        return new Config();
    }

    public static void save() {
        try { Files.writeString(file(), new Gson().toJson(data)); }
        catch (Exception e) { e.printStackTrace(); }
    }
}

{"schemaVersion":1,"id":"kaisercosmetics","version":"1.0.0","name":"Kaiser Cosmetics",
"description":"Drachen, Mini-Spieler und Kill-Effekte","environment":"client",
"entrypoints":{"client":["de.kaiser.KaiserMod"]},
"depends":{"minecraft":"1.21.11","fabric-api":"*","java":">=21"}}

{"key.kaisercosmetics.menu":"Menü öffnen","key.category.kaisercosmetics.main":"Kaiser Cosmetics"}

{"key.kaisercosmetics.menu":"Menü öffnen","key.category.kaisercosmetics.main":"Kaiser Cosmetics"}

KAISER COSMETICS (Fabric, Minecraft Java 1.21.11)

Bauen:
1. JDK 21 und IntelliJ IDEA Community installieren.
2. ZIP entpacken, den Ordner in IntelliJ öffnen, Gradle laden lassen (Internet nötig).
3. Rechts im Gradle-Fenster: Tasks > build > build.
4. Die Mod liegt in build/libs/kaiser-cosmetics-1.0.0.jar (nicht die -sources Datei).

Installieren:
Fabric Loader für 1.21.11 installieren, dann die Mod und die Fabric API in den mods-Ordner legen.

Im Spiel: Taste Tab öffnet das Menü. Mit F5 siehst du deine Cosmetics an dir.

plugins { id 'net.fabricmc.fabric-loom-remap' version '1.14-SNAPSHOT' }
version = '1.0.0'
group = 'de.kaiser'
dependencies {
    minecraft 'com.mojang:minecraft:1.21.11'
    mappings loom.officialMojangMappings()
    modImplementation 'net.fabricmc:fabric-loader:0.18.1'
    modImplementation 'net.fabricmc.fabric-api:fabric-api:0.141.3+1.21.11'
}
java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
tasks.withType(JavaCompile).configureEach { options.encoding = 'UTF-8' }

org.gradle.jvmargs=-Xmx2G

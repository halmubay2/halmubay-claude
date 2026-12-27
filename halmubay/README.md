# Halmubay — Claude eklentisi

Halmubay, Linux, macOS ve Windows sunucularınızı Claude ile sohbet ederek yönetmenizi sağlar. Bu eklenti iki şey getirir: Halmubay bağlayıcısı (uzak MCP sunucusu: `https://halmubay.com.tr/mcp/claude`) ve Claude'a sunucuları güvenli yönetmeyi anlatan bir beceri (skill). Ayrıca Cowork ve Claude Code'da `/halmubay:durum` ve `/halmubay:teshis` komutları gelir.

## Kurulum

- **claude.ai / Claude masaüstü (Cowork dahil):** Özelleştir (Customize) → Eklentiler (Plugins) → Ekle (Add) → Eklenti yükle (Upload plugin) → bu zip'i seçin. Sonra eklentinin Bağlayıcılar (Connectors) sekmesinde Halmubay'ı bağlayın; açılan Halmubay sayfasında kendi hesabınızla giriş yapıp izin verin.
- **Claude Code:** `claude --plugin-dir ./halmubay` ya da pazar yerinden `/plugin install halmubay@halmubay`. İlk araç çağrısında `/mcp` → Halmubay → Authenticate.
- Ayrıntılı kılavuz: https://halmubay.com.tr/belgeler/claude

## Kullanım

"Sunucularımı listele", "web-1'e geç", "site neden yavaş?", "tüm sunucularda disk durumunu göster" deyin. Okuma araçları doğrudan çalışır; yeniden başlatma, silme, dosya yazma gibi değişiklikler Claude'da sizin onayınızı, riskli olanlar ayrıca Halmubay onay kodunu ister.

## Hangi veriler nereye gider?

Eklentinin kendisi veri toplamaz ve saklamaz; içinde parola, anahtar ya da çalıştırılabilir dosya yoktur. Siz sorduğunuzda komut çıktıları ve dosya içerikleri sunucunuzdaki Halmubay ajanından Halmubay merkezi (https://halmubay.com.tr) üzerinden Claude'a (Anthropic) iletilir. Merkez yalnızca işlemin adını, zamanını ve sonucunu kaydeder. Gizlilik politikası: https://halmubay.com.tr/yasal/gizlilik · Güven ve doğrulama: https://halmubay.com.tr/guven

---

# Halmubay — Claude plugin (English)

Halmubay lets you manage your Linux, macOS and Windows servers by chatting with Claude. This plugin adds the Halmubay connector (remote MCP server `https://halmubay.com.tr/mcp/claude`) and a skill that teaches Claude a safe server-management workflow, plus the `/halmubay:durum` and `/halmubay:teshis` commands in Cowork and Claude Code.

Install on claude.ai or Claude Desktop with Customize → Plugins → Add → Upload plugin, then connect Halmubay on the plugin's Connectors tab and sign in with your own Halmubay account. In Claude Code use `claude --plugin-dir ./halmubay` or the marketplace. Read tools run directly; every change asks for your approval in Claude, and risky actions also need a Halmubay confirmation code.

Data: the plugin itself collects and stores nothing and contains no secrets or executables. When you ask, command output and file contents travel from the Halmubay agent on your server through the Halmubay hub (https://halmubay.com.tr) to Claude (Anthropic). The hub records only the action name, time and result. Privacy policy: https://halmubay.com.tr/yasal/gizlilik · Trust and verification: https://halmubay.com.tr/guven

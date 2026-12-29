Last updated: 2026-12-01

# مكتبة pynacl للغة APL

تشفير NaCl. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nacl`.

## التثبيت

```
عمار مكتبة تحميل pynacl
```

أو من داخل مشروعك:

```apl
استورد nacl
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nacl`، فلازم تكون متسطبة:

```
pip install pynacl
```

## الكلمات اللي بتضيفها

**261 عنصراً عربياً** (الدوال: 135، الثوابت: 126).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نشل_بوبليك_بريفات_مفتاح` | `nacl.public.PrivateKey` | دالة |
| `نشل_بوبليك_بريفات_مفتاح_جينيرات` | `nacl.public.PrivateKey.generate` | دالة |
| `نشل_بوبليك_بريفات_مفتاح_فروم_سيد` | `nacl.public.PrivateKey.from_seed` | دالة |
| `نشل_بوبليك_بوبليك_مفتاح` | `nacl.public.PublicKey` | دالة |
| `نشل_بوبليك_بوكس` | `nacl.public.Box` | دالة |
| `نشل_بوبليك_بوكس_ديكريبت` | `nacl.public.Box.decrypt` | دالة |
| `نشل_بوبليك_بوكس_ديكود` | `nacl.public.Box.decode` | دالة |
| `نشل_بوبليك_بوكس_شاريد_مفتاح` | `nacl.public.Box.shared_key` | دالة |
| `نشل_بوبليك_بوكس_ينكريبت` | `nacl.public.Box.encrypt` | دالة |
| `نشل_بوبليك_سيليد_بوكس` | `nacl.public.SealedBox` | دالة |
| `نشل_بوبليك_سيليد_بوكس_ديكريبت` | `nacl.public.SealedBox.decrypt` | دالة |
| `نشل_بوبليك_سيليد_بوكس_ينكريبت` | `nacl.public.SealedBox.encrypt` | دالة |
| `نشل_بوهاش_ارجون_2_ي_كدف` | `nacl.pwhash.argon2i.kdf` | دالة |
| `نشل_بوهاش_ارجون_2_ي_نص` | `nacl.pwhash.argon2i.str` | دالة |
| `نشل_بوهاش_ارجون_2_يد_كدف` | `nacl.pwhash.argon2id.kdf` | دالة |
| `نشل_بوهاش_ارجون_2_يد_نص` | `nacl.pwhash.argon2id.str` | دالة |
| `نشل_بوهاش_سكريبت_فيريفي` | `nacl.pwhash.scrypt.verify` | دالة |
| `نشل_بوهاش_سكريبت_كدف` | `nacl.pwhash.scrypt.kdf` | دالة |
| `نشل_بوهاش_سكريبت_نص` | `nacl.pwhash.scrypt.str` | دالة |
| `نشل_بوهاش_فيريفي` | `nacl.pwhash.verify` | دالة |
| `نشل_بيندينجس_سوديوم_كور_سوديوم_ينيت` | `nacl.bindings.sodium_core.sodium_init` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_ايجيس_128_ل_ديكريبت` | `nacl.bindings.crypto_aead.crypto_aead_aegis128l_decrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_ايجيس_128_ل_ينكريبت` | `nacl.bindings.crypto_aead.crypto_aead_aegis128l_encrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_ايجيس_256_ديكريبت` | `nacl.bindings.crypto_aead.crypto_aead_aegis256_decrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_ايجيس_256_ينكريبت` | `nacl.bindings.crypto_aead.crypto_aead_aegis256_encrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_ايس_256_جكم_ديكريبت` | `nacl.bindings.crypto_aead.crypto_aead_aes256gcm_decrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_ايس_256_جكم_ينكريبت` | `nacl.bindings.crypto_aead.crypto_aead_aes256gcm_encrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_تشاتشا_20_بولي_1305_ديكريبت` | `nacl.bindings.crypto_aead.crypto_aead_chacha20poly1305_decrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_تشاتشا_20_بولي_1305_يتف_ديكريبت` | `nacl.bindings.crypto_aead.crypto_aead_chacha20poly1305_ietf_decrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_تشاتشا_20_بولي_1305_يتف_ينكريبت` | `nacl.bindings.crypto_aead.crypto_aead_chacha20poly1305_ietf_encrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_تشاتشا_20_بولي_1305_ينكريبت` | `nacl.bindings.crypto_aead.crypto_aead_chacha20poly1305_encrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_كستشاتشا_20_بولي_1305_يتف_ديكريبت` | `nacl.bindings.crypto_aead.crypto_aead_xchacha20poly1305_ietf_decrypt` | دالة |
| `نشل_بيندينجس_كريبتو_ايد_كريبتو_ايد_كستشاتشا_20_بولي_1305_يتف_ينكريبت` | `nacl.bindings.crypto_aead.crypto_aead_xchacha20poly1305_ietf_encrypt` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_كريبتو_بوهاش_الج` | `nacl.bindings.crypto_pwhash.crypto_pwhash_alg` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_كريبتو_بوهاش_سكريبتسالسا_208_شا_256_ل` | `nacl.bindings.crypto_pwhash.crypto_pwhash_scryptsalsa208sha256_ll` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_كريبتو_بوهاش_سكريبتسالسا_208_شا_256_نص` | `nacl.bindings.crypto_pwhash.crypto_pwhash_scryptsalsa208sha256_str` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_كريبتو_بوهاش_سكريبتسالسا_208_شا_256_نص_فيريفي` | `nacl.bindings.crypto_pwhash.crypto_pwhash_scryptsalsa208sha256_str_verify` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_كريبتو_بوهاش_نص_الج` | `nacl.bindings.crypto_pwhash.crypto_pwhash_str_alg` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_كريبتو_بوهاش_نص_فيريفي` | `nacl.bindings.crypto_pwhash.crypto_pwhash_str_verify` | دالة |
| `نشل_بيندينجس_كريبتو_بوهاش_ناكل_بيندينجس_بيك_سكريبت_بارامس` | `nacl.bindings.crypto_pwhash.nacl_bindings_pick_scrypt_params` | دالة |
| `نشل_بيندينجس_كريبتو_جينيريتشاش_بلاك_2_حالة` | `nacl.bindings.crypto_generichash.Blake2State` | دالة |
| `نشل_بيندينجس_كريبتو_جينيريتشاش_بلاك_2_حالة_انسخ` | `nacl.bindings.crypto_generichash.Blake2State.copy` | دالة |
| `نشل_بيندينجس_كريبتو_جينيريتشاش_جينيريتشاش_بلاك_2_ب_حدّث` | `nacl.bindings.crypto_generichash.generichash_blake2b_update` | دالة |
| `نشل_بيندينجس_كريبتو_جينيريتشاش_جينيريتشاش_بلاك_2_ب_سالت_بيرسونال` | `nacl.bindings.crypto_generichash.generichash_blake2b_salt_personal` | دالة |
| `نشل_بيندينجس_كريبتو_جينيريتشاش_جينيريتشاش_بلاك_2_ب_فينال` | `nacl.bindings.crypto_generichash.generichash_blake2b_final` | دالة |
| `نشل_بيندينجس_كريبتو_جينيريتشاش_جينيريتشاش_بلاك_2_ب_ينيت` | `nacl.bindings.crypto_generichash.generichash_blake2b_init` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_بوش` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_push` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_بول` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_pull` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_حالة` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_state` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_ريكي` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_rekey` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_كيجين` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_keygen` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_ينيت_بوش` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_init_push` | دالة |
| `نشل_بيندينجس_كريبتو_سيكريتستريم_كريبتو_سيكريتستريم_كستشاتشا_20_بولي_1305_ينيت_بول` | `nacl.bindings.crypto_secretstream.crypto_secretstream_xchacha20poly1305_init_pull` | دالة |
| `نشل_بيندينجس_كريبتو_شورثاش_كريبتو_شورثاش_سيفاش_24` | `nacl.bindings.crypto_shorthash.crypto_shorthash_siphash24` | دالة |
| `نشل_بيندينجس_كريبتو_شورثاش_كريبتو_شورثاش_سيفاشكس_24` | `nacl.bindings.crypto_shorthash.crypto_shorthash_siphashx24` | دالة |
| `نشل_بيندينجس_كريبتو_كس_كريبتو_كس_سيد_كيبير` | `nacl.bindings.crypto_kx.crypto_kx_seed_keypair` | دالة |
| `نشل_بيندينجس_كريبتو_كس_كريبتو_كس_سيرفير_سيسيون_مفاتيح` | `nacl.bindings.crypto_kx.crypto_kx_server_session_keys` | دالة |
| `نشل_بيندينجس_كريبتو_كس_كريبتو_كس_كلينت_سيسيون_مفاتيح` | `nacl.bindings.crypto_kx.crypto_kx_client_session_keys` | دالة |
| `نشل_بيندينجس_كريبتو_كس_كريبتو_كس_كيبير` | `nacl.bindings.crypto_kx.crypto_kx_keypair` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_أضف` | `nacl.bindings.crypto_core.crypto_core_ed25519_add` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_أضف` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_add` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_ريدوك` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_reduce` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_سوب` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_sub` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_كومبليمينت` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_complement` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_مول` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_mul` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_نيجات` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_negate` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سكالار_ينفيرت` | `nacl.bindings.crypto_core.crypto_core_ed25519_scalar_invert` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_سوب` | `nacl.bindings.crypto_core.crypto_core_ed25519_sub` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_فروم_ونيفورم` | `nacl.bindings.crypto_core.crypto_core_ed25519_from_uniform` | دالة |
| `نشل_بيندينجس_كريبتو_كور_كريبتو_كور_يد_25519_هل_فاليد_بوينت` | `nacl.bindings.crypto_core.crypto_core_ed25519_is_valid_point` | دالة |
| `نشل_بيندينجس_وتيلس_سوديوم_أضف` | `nacl.bindings.utils.sodium_add` | دالة |
| `نشل_بيندينجس_وتيلس_سوديوم_حشو` | `nacl.bindings.utils.sodium_pad` | دالة |
| `نشل_بيندينجس_وتيلس_سوديوم_ميمكمب` | `nacl.bindings.utils.sodium_memcmp` | دالة |
| `نشل_بيندينجس_وتيلس_سوديوم_ونباد` | `nacl.bindings.utils.sodium_unpad` | دالة |
| `نشل_بيندينجس_وتيلس_سوديوم_ينكريمينت` | `nacl.bindings.utils.sodium_increment` | دالة |
| `نشل_سيجنينج_سيجنيد_ميساج` | `nacl.signing.SignedMessage` | دالة |
| `نشل_سيجنينج_سيجنينج_مفتاح` | `nacl.signing.SigningKey` | دالة |
| `نشل_سيجنينج_سيجنينج_مفتاح_إلى_كورف_25519_بريفات_مفتاح` | `nacl.signing.SigningKey.to_curve25519_private_key` | دالة |
| `نشل_سيجنينج_سيجنينج_مفتاح_جينيرات` | `nacl.signing.SigningKey.generate` | دالة |
| `نشل_سيجنينج_سيجنينج_مفتاح_سيجن` | `nacl.signing.SigningKey.sign` | دالة |
| `نشل_سيجنينج_فيريفي_مفتاح` | `nacl.signing.VerifyKey` | دالة |
| `نشل_سيجنينج_فيريفي_مفتاح_إلى_كورف_25519_بوبليك_مفتاح` | `nacl.signing.VerifyKey.to_curve25519_public_key` | دالة |
| `نشل_سيجنينج_فيريفي_مفتاح_فيريفي` | `nacl.signing.VerifyKey.verify` | دالة |
| `نشل_سيكريت_ايد` | `nacl.secret.Aead` | دالة |
| `نشل_سيكريت_ايد_ديكريبت` | `nacl.secret.Aead.decrypt` | دالة |
| `نشل_سيكريت_ايد_ينكريبت` | `nacl.secret.Aead.encrypt` | دالة |
| `نشل_سيكريت_سيكريت_بوكس` | `nacl.secret.SecretBox` | دالة |
| `نشل_سيكريت_سيكريت_بوكس_ديكريبت` | `nacl.secret.SecretBox.decrypt` | دالة |
| `نشل_سيكريت_سيكريت_بوكس_ينكريبت` | `nacl.secret.SecretBox.encrypt` | دالة |
| `نشل_هاش_بلاك_2_ب` | `nacl.hash.blake2b` | دالة |
| `نشل_هاش_سيفاش_24` | `nacl.hash.siphash24` | دالة |
| `نشل_هاش_سيفاشكس_24` | `nacl.hash.siphashx24` | دالة |
| `نشل_هاش_شا_256` | `nacl.hash.sha256` | دالة |
| `نشل_هاش_شا_512` | `nacl.hash.sha512` | دالة |
| `نشل_هاشليب_بلاك_2_ب` | `nacl.hashlib.blake2b` | دالة |
| `نشل_هاشليب_بلاك_2_ب_انسخ` | `nacl.hashlib.blake2b.copy` | دالة |
| `نشل_هاشليب_بلاك_2_ب_حدّث` | `nacl.hashlib.blake2b.update` | دالة |
| `نشل_هاشليب_بلاك_2_ب_ديجيست` | `nacl.hashlib.blake2b.digest` | دالة |
| `نشل_هاشليب_بلاك_2_ب_هيكسديجيست` | `nacl.hashlib.blake2b.hexdigest` | دالة |
| `نشل_هاشليب_سكريبت` | `nacl.hashlib.scrypt` | دالة |
| `نشل_وتيلس_بايتات_اس_نص` | `nacl.utils.bytes_as_string` | دالة |
| `نشل_وتيلس_راندومبيتيس_ديتيرمينيستيك` | `nacl.utils.randombytes_deterministic` | دالة |
| `نشل_وتيلس_عشوائي` | `nacl.utils.random` | دالة |
| `نشل_وتيلس_نص_فيكسير` | `nacl.utils.StringFixer` | دالة |
| `نشل_وتيلس_ينكريبتيد_ميساج` | `nacl.utils.EncryptedMessage` | دالة |
| `نشل_يكسيبتيونس_اسيرتيون_خطأ` | `nacl.exceptions.AssertionError` | دالة |
| `نشل_يكسيبتيونس_باد_سيجناتور_خطأ` | `nacl.exceptions.BadSignatureError` | دالة |
| `نشل_يكسيبتيونس_رونتيم_خطأ` | `nacl.exceptions.RuntimeError` | دالة |
| `نشل_يكسيبتيونس_قيمة_خطأ` | `nacl.exceptions.ValueError` | دالة |
| `نشل_يكسيبتيونس_كريبت_بريفيكس_خطأ` | `nacl.exceptions.CryptPrefixError` | دالة |
| `نشل_يكسيبتيونس_كريبتو_خطأ` | `nacl.exceptions.CryptoError` | دالة |
| `نشل_يكسيبتيونس_نوع_خطأ` | `nacl.exceptions.TypeError` | دالة |
| `نشل_يكسيبتيونس_ونافيلابل_خطأ` | `nacl.exceptions.UnavailableError` | دالة |
| `نشل_يكسيبتيونس_ينسور` | `nacl.exceptions.ensure` | دالة |
| `نشل_يكسيبتيونس_ينفاليدكي_خطأ` | `nacl.exceptions.InvalidkeyError` | دالة |
| `نشل_ينكودينج_URL_ساف_أساس_64_ينكودير` | `nacl.encoding.URLSafeBase64Encoder` | دالة |
| `نشل_ينكودينج_URL_ساف_أساس_64_ينكودير_ديكود` | `nacl.encoding.URLSafeBase64Encoder.decode` | دالة |
| `نشل_ينكودينج_URL_ساف_أساس_64_ينكودير_ينكود` | `nacl.encoding.URLSafeBase64Encoder.encode` | دالة |
| `نشل_ينكودينج_أساس_16_ينكودير` | `nacl.encoding.Base16Encoder` | دالة |
| `نشل_ينكودينج_أساس_16_ينكودير_ديكود` | `nacl.encoding.Base16Encoder.decode` | دالة |
| `نشل_ينكودينج_أساس_16_ينكودير_ينكود` | `nacl.encoding.Base16Encoder.encode` | دالة |
| `نشل_ينكودينج_أساس_32_ينكودير` | `nacl.encoding.Base32Encoder` | دالة |
| `نشل_ينكودينج_أساس_32_ينكودير_ديكود` | `nacl.encoding.Base32Encoder.decode` | دالة |
| `نشل_ينكودينج_أساس_32_ينكودير_ينكود` | `nacl.encoding.Base32Encoder.encode` | دالة |
| `نشل_ينكودينج_أساس_64_ينكودير` | `nacl.encoding.Base64Encoder` | دالة |
| `نشل_ينكودينج_أساس_64_ينكودير_ديكود` | `nacl.encoding.Base64Encoder.decode` | دالة |
| `نشل_ينكودينج_أساس_64_ينكودير_ينكود` | `nacl.encoding.Base64Encoder.encode` | دالة |
| `نشل_ينكودينج_راو_ينكودير` | `nacl.encoding.RawEncoder` | دالة |
| `نشل_ينكودينج_راو_ينكودير_ديكود` | `nacl.encoding.RawEncoder.decode` | دالة |
| `نشل_ينكودينج_راو_ينكودير_ينكود` | `nacl.encoding.RawEncoder.encode` | دالة |
| `نشل_ينكودينج_هيكس_ينكودير` | `nacl.encoding.HexEncoder` | دالة |
| `نشل_ينكودينج_هيكس_ينكودير_ديكود` | `nacl.encoding.HexEncoder.decode` | دالة |
| `نشل_ينكودينج_هيكس_ينكودير_ينكود` | `nacl.encoding.HexEncoder.encode` | دالة |
| `نشل_ينكودينج_ينكودابل` | `nacl.encoding.Encodable` | دالة |
| `نشل_ينكودينج_ينكودابل_ينكود` | `nacl.encoding.Encodable.encode` | دالة |
| `نشل_بوبليك_بريفات_مفتاح_SEED_SIZE` | `nacl.public.PrivateKey.SEED_SIZE` | ثابت |
| `نشل_بوبليك_بريفات_مفتاح_SIZE` | `nacl.public.PrivateKey.SIZE` | ثابت |
| `نشل_بوبليك_بوبليك_مفتاح_SIZE` | `nacl.public.PublicKey.SIZE` | ثابت |
| `نشل_بوبليك_بوكس_NONCE_SIZE` | `nacl.public.Box.NONCE_SIZE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ALG` | `nacl.pwhash.argon2i.ALG` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_BYTES_MAX` | `nacl.pwhash.argon2i.BYTES_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_BYTES_MIN` | `nacl.pwhash.argon2i.BYTES_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_باسود_MAX` | `nacl.pwhash.argon2i.PASSWD_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_باسود_MIN` | `nacl.pwhash.argon2i.PASSWD_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_بوهاش_SIZE` | `nacl.pwhash.argon2i.PWHASH_SIZE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_سالتبيتيس` | `nacl.pwhash.argon2i.SALTBYTES` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ستربريفيكس` | `nacl.pwhash.argon2i.STRPREFIX` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ميمليميت_MAX` | `nacl.pwhash.argon2i.MEMLIMIT_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ميمليميت_MIN` | `nacl.pwhash.argon2i.MEMLIMIT_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ميمليميت_سينسيتيف` | `nacl.pwhash.argon2i.MEMLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ميمليميت_موديرات` | `nacl.pwhash.argon2i.MEMLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_ميمليميت_ينتيراكتيف` | `nacl.pwhash.argon2i.MEMLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_وبسليميت_MAX` | `nacl.pwhash.argon2i.OPSLIMIT_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_وبسليميت_MIN` | `nacl.pwhash.argon2i.OPSLIMIT_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_وبسليميت_سينسيتيف` | `nacl.pwhash.argon2i.OPSLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_وبسليميت_موديرات` | `nacl.pwhash.argon2i.OPSLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_ارجون_2_ي_وبسليميت_ينتيراكتيف` | `nacl.pwhash.argon2i.OPSLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ALG` | `nacl.pwhash.argon2id.ALG` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_BYTES_MAX` | `nacl.pwhash.argon2id.BYTES_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_BYTES_MIN` | `nacl.pwhash.argon2id.BYTES_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_باسود_MAX` | `nacl.pwhash.argon2id.PASSWD_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_باسود_MIN` | `nacl.pwhash.argon2id.PASSWD_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_بوهاش_SIZE` | `nacl.pwhash.argon2id.PWHASH_SIZE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_سالتبيتيس` | `nacl.pwhash.argon2id.SALTBYTES` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ستربريفيكس` | `nacl.pwhash.argon2id.STRPREFIX` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ميمليميت_MAX` | `nacl.pwhash.argon2id.MEMLIMIT_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ميمليميت_MIN` | `nacl.pwhash.argon2id.MEMLIMIT_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ميمليميت_سينسيتيف` | `nacl.pwhash.argon2id.MEMLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ميمليميت_موديرات` | `nacl.pwhash.argon2id.MEMLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_ميمليميت_ينتيراكتيف` | `nacl.pwhash.argon2id.MEMLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_وبسليميت_MAX` | `nacl.pwhash.argon2id.OPSLIMIT_MAX` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_وبسليميت_MIN` | `nacl.pwhash.argon2id.OPSLIMIT_MIN` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_وبسليميت_سينسيتيف` | `nacl.pwhash.argon2id.OPSLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_وبسليميت_موديرات` | `nacl.pwhash.argon2id.OPSLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_ارجون_2_يد_وبسليميت_ينتيراكتيف` | `nacl.pwhash.argon2id.OPSLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_باسود_MAX` | `nacl.pwhash.PASSWD_MAX` | ثابت |
| `نشل_بوهاش_باسود_MIN` | `nacl.pwhash.PASSWD_MIN` | ثابت |
| `نشل_بوهاش_بوهاش_SIZE` | `nacl.pwhash.PWHASH_SIZE` | ثابت |
| `نشل_بوهاش_ستربريفيكس` | `nacl.pwhash.STRPREFIX` | ثابت |
| `نشل_بوهاش_سكريبت_BYTES_MAX` | `nacl.pwhash.scrypt.BYTES_MAX` | ثابت |
| `نشل_بوهاش_سكريبت_BYTES_MIN` | `nacl.pwhash.scrypt.BYTES_MIN` | ثابت |
| `نشل_بوهاش_سكريبت_افيلابل` | `nacl.pwhash.scrypt.AVAILABLE` | ثابت |
| `نشل_بوهاش_سكريبت_باسود_MAX` | `nacl.pwhash.scrypt.PASSWD_MAX` | ثابت |
| `نشل_بوهاش_سكريبت_باسود_MIN` | `nacl.pwhash.scrypt.PASSWD_MIN` | ثابت |
| `نشل_بوهاش_سكريبت_بوهاش_SIZE` | `nacl.pwhash.SCRYPT_PWHASH_SIZE` | ثابت |
| `نشل_بوهاش_سكريبت_بوهاش_SIZE_2` | `nacl.pwhash.scrypt.PWHASH_SIZE` | ثابت |
| `نشل_بوهاش_سكريبت_سالتبيتيس` | `nacl.pwhash.SCRYPT_SALTBYTES` | ثابت |
| `نشل_بوهاش_سكريبت_سالتبيتيس_2` | `nacl.pwhash.scrypt.SALTBYTES` | ثابت |
| `نشل_بوهاش_سكريبت_ستربريفيكس` | `nacl.pwhash.scrypt.STRPREFIX` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_MAX` | `nacl.pwhash.scrypt.MEMLIMIT_MAX` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_MIN` | `nacl.pwhash.scrypt.MEMLIMIT_MIN` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_سينسيتيف` | `nacl.pwhash.SCRYPT_MEMLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_سينسيتيف_2` | `nacl.pwhash.scrypt.MEMLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_موديرات` | `nacl.pwhash.scrypt.MEMLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_ينتيراكتيف` | `nacl.pwhash.SCRYPT_MEMLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_سكريبت_ميمليميت_ينتيراكتيف_2` | `nacl.pwhash.scrypt.MEMLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_MAX` | `nacl.pwhash.scrypt.OPSLIMIT_MAX` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_MIN` | `nacl.pwhash.scrypt.OPSLIMIT_MIN` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_سينسيتيف` | `nacl.pwhash.SCRYPT_OPSLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_سينسيتيف_2` | `nacl.pwhash.scrypt.OPSLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_موديرات` | `nacl.pwhash.scrypt.OPSLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_ينتيراكتيف` | `nacl.pwhash.SCRYPT_OPSLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_سكريبت_وبسليميت_ينتيراكتيف_2` | `nacl.pwhash.scrypt.OPSLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_ميمليميت_MAX` | `nacl.pwhash.MEMLIMIT_MAX` | ثابت |
| `نشل_بوهاش_ميمليميت_MIN` | `nacl.pwhash.MEMLIMIT_MIN` | ثابت |
| `نشل_بوهاش_ميمليميت_سينسيتيف` | `nacl.pwhash.MEMLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_ميمليميت_موديرات` | `nacl.pwhash.MEMLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_ميمليميت_ينتيراكتيف` | `nacl.pwhash.MEMLIMIT_INTERACTIVE` | ثابت |
| `نشل_بوهاش_وبسليميت_MAX` | `nacl.pwhash.OPSLIMIT_MAX` | ثابت |
| `نشل_بوهاش_وبسليميت_MIN` | `nacl.pwhash.OPSLIMIT_MIN` | ثابت |
| `نشل_بوهاش_وبسليميت_سينسيتيف` | `nacl.pwhash.OPSLIMIT_SENSITIVE` | ثابت |
| `نشل_بوهاش_وبسليميت_موديرات` | `nacl.pwhash.OPSLIMIT_MODERATE` | ثابت |
| `نشل_بوهاش_وبسليميت_ينتيراكتيف` | `nacl.pwhash.OPSLIMIT_INTERACTIVE` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_LOG2_وينت64_MAX` | `nacl.bindings.crypto_pwhash.LOG2_UINT64_MAX` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_MAX_MEM` | `nacl.bindings.crypto_pwhash.SCRYPT_MAX_MEM` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_PR_MAX` | `nacl.bindings.crypto_pwhash.SCRYPT_PR_MAX` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_سالتبيتيس` | `nacl.bindings.crypto_pwhash.SCRYPT_SALTBYTES` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_ستربيتيس` | `nacl.bindings.crypto_pwhash.SCRYPT_STRBYTES` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_ميمليميت_سينسيتيف` | `nacl.bindings.crypto_pwhash.SCRYPT_MEMLIMIT_SENSITIVE` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_ميمليميت_ينتيراكتيف` | `nacl.bindings.crypto_pwhash.SCRYPT_MEMLIMIT_INTERACTIVE` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_وبسليميت_سينسيتيف` | `nacl.bindings.crypto_pwhash.SCRYPT_OPSLIMIT_SENSITIVE` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_سكريبت_وبسليميت_ينتيراكتيف` | `nacl.bindings.crypto_pwhash.SCRYPT_OPSLIMIT_INTERACTIVE` | ثابت |
| `نشل_بيندينجس_كريبتو_بوهاش_وينت64_MAX` | `nacl.bindings.crypto_pwhash.UINT64_MAX` | ثابت |
| `نشل_بيندينجس_كريبتو_شورثاش_BYTES` | `nacl.bindings.crypto_shorthash.BYTES` | ثابت |
| `نشل_بيندينجس_كريبتو_شورثاش_كسبيتيس` | `nacl.bindings.crypto_shorthash.XBYTES` | ثابت |
| `نشل_بيندينجس_كريبتو_شورثاش_كسكيبيتيس` | `nacl.bindings.crypto_shorthash.XKEYBYTES` | ثابت |
| `نشل_بيندينجس_كريبتو_شورثاش_كيبيتيس` | `nacl.bindings.crypto_shorthash.KEYBYTES` | ثابت |
| `نشل_سيكريت_ايد_KEY_SIZE` | `nacl.secret.Aead.KEY_SIZE` | ثابت |
| `نشل_سيكريت_ايد_NONCE_SIZE` | `nacl.secret.Aead.NONCE_SIZE` | ثابت |
| `نشل_سيكريت_ايد_ماكبيتيس` | `nacl.secret.Aead.MACBYTES` | ثابت |
| `نشل_سيكريت_ايد_ميساجيبيتيس_MAX` | `nacl.secret.Aead.MESSAGEBYTES_MAX` | ثابت |
| `نشل_سيكريت_سيكريت_بوكس_KEY_SIZE` | `nacl.secret.SecretBox.KEY_SIZE` | ثابت |
| `نشل_سيكريت_سيكريت_بوكس_NONCE_SIZE` | `nacl.secret.SecretBox.NONCE_SIZE` | ثابت |
| `نشل_سيكريت_سيكريت_بوكس_ماكبيتيس` | `nacl.secret.SecretBox.MACBYTES` | ثابت |
| `نشل_سيكريت_سيكريت_بوكس_ميساجيبيتيس_MAX` | `nacl.secret.SecretBox.MESSAGEBYTES_MAX` | ثابت |
| `نشل_هاش_بلاكي2ب_BYTES` | `nacl.hash.BLAKE2B_BYTES` | ثابت |
| `نشل_هاش_بلاكي2ب_BYTES_MAX` | `nacl.hash.BLAKE2B_BYTES_MAX` | ثابت |
| `نشل_هاش_بلاكي2ب_BYTES_MIN` | `nacl.hash.BLAKE2B_BYTES_MIN` | ثابت |
| `نشل_هاش_بلاكي2ب_بيرسونالبيتيس` | `nacl.hash.BLAKE2B_PERSONALBYTES` | ثابت |
| `نشل_هاش_بلاكي2ب_سالتبيتيس` | `nacl.hash.BLAKE2B_SALTBYTES` | ثابت |
| `نشل_هاش_بلاكي2ب_كيبيتيس` | `nacl.hash.BLAKE2B_KEYBYTES` | ثابت |
| `نشل_هاش_بلاكي2ب_كيبيتيس_MAX` | `nacl.hash.BLAKE2B_KEYBYTES_MAX` | ثابت |
| `نشل_هاش_بلاكي2ب_كيبيتيس_MIN` | `nacl.hash.BLAKE2B_KEYBYTES_MIN` | ثابت |
| `نشل_هاش_سيفاش_BYTES` | `nacl.hash.SIPHASH_BYTES` | ثابت |
| `نشل_هاش_سيفاش_كيبيتيس` | `nacl.hash.SIPHASH_KEYBYTES` | ثابت |
| `نشل_هاش_سيفاشكس_BYTES` | `nacl.hash.SIPHASHX_BYTES` | ثابت |
| `نشل_هاش_سيفاشكس_افيلابل` | `nacl.hash.SIPHASHX_AVAILABLE` | ثابت |
| `نشل_هاش_سيفاشكس_كيبيتيس` | `nacl.hash.SIPHASHX_KEYBYTES` | ثابت |
| `نشل_هاشليب_BYTES` | `nacl.hashlib.BYTES` | ثابت |
| `نشل_هاشليب_BYTES_MAX` | `nacl.hashlib.BYTES_MAX` | ثابت |
| `نشل_هاشليب_BYTES_MIN` | `nacl.hashlib.BYTES_MIN` | ثابت |
| `نشل_هاشليب_بلاك_2_ب_MAX_KEY_SIZE` | `nacl.hashlib.blake2b.MAX_KEY_SIZE` | ثابت |
| `نشل_هاشليب_بلاك_2_ب_MAX_ديجيست_SIZE` | `nacl.hashlib.blake2b.MAX_DIGEST_SIZE` | ثابت |
| `نشل_هاشليب_بلاك_2_ب_SALT_SIZE` | `nacl.hashlib.blake2b.SALT_SIZE` | ثابت |
| `نشل_هاشليب_بلاك_2_ب_بيرسون_SIZE` | `nacl.hashlib.blake2b.PERSON_SIZE` | ثابت |
| `نشل_هاشليب_بيرسونالبيتيس` | `nacl.hashlib.PERSONALBYTES` | ثابت |
| `نشل_هاشليب_سالتبيتيس` | `nacl.hashlib.SALTBYTES` | ثابت |
| `نشل_هاشليب_سكريبت_افيلابل` | `nacl.hashlib.SCRYPT_AVAILABLE` | ثابت |
| `نشل_هاشليب_كيبيتيس` | `nacl.hashlib.KEYBYTES` | ثابت |
| `نشل_هاشليب_كيبيتيس_MAX` | `nacl.hashlib.KEYBYTES_MAX` | ثابت |
| `نشل_هاشليب_كيبيتيس_MIN` | `nacl.hashlib.KEYBYTES_MIN` | ثابت |

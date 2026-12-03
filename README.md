# TASKFLOW Backend

Node.js ve Express.js ile geliştirilmiş, görev ve proje yönetimi için REST API. Görev kayıtları `src/data/tasks.json` dosyasında saklanır.

## Özellikler

- Görev oluşturma, listeleme, detay görüntüleme, güncelleme ve silme (CRUD)
- `title`, `status` ve `priority` alanları için temel istek doğrulaması
- Her isteğin HTTP metodu, adresi ve zaman damgasını yazan logger middleware'i
- JSON dosyası üzerinden görev verisi saklama

## Gereksinimler

- Node.js 18 veya üzeri
- npm
- Postman (API isteklerini denemek için)

## Kurulum ve çalıştırma

Proje klasöründe terminal açıp şu komutları çalıştırın:

```bash
npm install
npm run dev
```

API `http://localhost:3000` adresinde başlar. Normal modda çalıştırmak için `npm start` kullanabilirsiniz. Sunucuyu durdurmak için terminalde `Ctrl+C` tuşlarına basın.

## API uçları

| Metot | Uç nokta | Açıklama | Başarılı yanıt |
|---|---|---|---|
| POST | `/api/tasks` | Yeni görev oluşturur | `201 Created` |
| GET | `/api/tasks` | Tüm görevleri listeler | `200 OK` |
| GET | `/api/tasks/:id` | Belirli bir görevin detayını getirir | `200 OK` |
| PUT | `/api/tasks/:id` | Görev alanlarını günceller | `200 OK` |
| DELETE | `/api/tasks/:id` | Görevi siler | `200 OK` |

Görev oluşturma örneği:

```json
{
  "title": "API dokümantasyonunu hazırla",
  "description": "Görev uçlarını belgele",
  "status": "pending",
  "priority": "high",
  "assignee": "Sümeyye",
  "project": "TASKFLOW"
}
```

`title` zorunludur. `status` için `pending` veya `completed`; `priority` için `low`, `medium` veya `high` değerleri kullanılabilir. Gönderilmezlerse varsayılan değerler sırasıyla `pending` ve `medium` olur.

## Proje yapısı

```text
TASKFLOW/
├── src/
│   ├── controllers/taskController.js
│   ├── data/tasks.json
│   ├── data/taskStore.js
│   ├── middleware/logger.js
│   ├── routes/taskRoutes.js
│   └── app.js
├── postman/Taskflow.postman_collection.json
├── screenshots/
├── API_DOCUMENTATION.md
├── PROJECT_OVERVIEW.md
├── package.json
└── README.md
```

## Postman koleksiyonu ve test sonuçları

Postman koleksiyonu: [`postman/Taskflow.postman_collection.json`](postman/Taskflow.postman_collection.json). Koleksiyonu Postman'e aktarın, sunucu çalışırken istekleri sırasıyla gönderin. Her isteğin beklenen HTTP durum kodunu ve yanıt gövdesini kontrol edin.

Aşağıdaki ekran görüntüleri başarılı CRUD isteklerini gösterir:

| İşlem | Sonuç |
|---|---|
| Görev oluşturma | ![POST ile görev oluşturma sonucu](screenshots/1_post_create_task.png) |
| Görevleri listeleme | ![GET ile görevleri listeleme sonucu](screenshots/2_get_all_tasks.png) |
| Görev detayını getirme | ![GET ile görev detayı sonucu](screenshots/3_get_task_by_id.png) |
| Görevi güncelleme | ![PUT ile görev güncelleme sonucu](screenshots/4_put_update_task.png) |
| Görevi silme | ![DELETE ile görev silme sonucu](screenshots/5_delete_task.png) |

## Proje belgeleri

- [Proje tanıtım dokümanı](PROJECT_OVERVIEW.md)
- [API tasarım dokümanı](API_DOCUMENTATION.md)

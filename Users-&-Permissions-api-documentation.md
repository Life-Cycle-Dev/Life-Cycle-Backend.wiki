### Task ที่เกี่ยวข้อง
- [[LCA-23] Create api login and Documentation](https://lifecycleapp.atlassian.net/browse/LCA-23)

### Register

**POST** `/api/user/register`

``` json
{
    "name" : "Thanawat Talabtong",
    "email" : "thanawat.k22000@gmail.com",
    "password": "testtest"
}
```


``` json
{
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiaWF0IjoxNjc1ODY5NzU5LCJleHAiOjE2Nzg0NjE3NTl9.I4eZJW_GKU4lvOtpu8WKVGmGNFsbqwokImHx7JQtXlc",
    "user": {
        "email": "thanawat.k22000@gmail.com",
        "name": "Thanawat Talabtong",
        "birthdate": null,
        "gender": null,
        "height": null,
        "weight": null
    }
}

```
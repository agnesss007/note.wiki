```
<div class="cover" @click='uploadCover()'>
    <input type="file" id="uploadcover" @change='handleUploadCover()' style="display: none" />
</div>
uploadCover () {
    let input = document.getElementById('uploadcover')
    return input.click()
},
handleUploadCover () {
    let input = document.getElementById('uploadcover')
    let formData = new FormData()
    formData.append('file', input.files[0])
    this.$http.post('/admin/files/upload', formData, { headers: { 'Content-Type': 'application/x-www-for    m-urlencoded' } }).then(res => {
    let file = res.data.data
    this.coverImg = file.url
})
},
```

https://juejin.im/entry/590ad4682f301e00582a78b5
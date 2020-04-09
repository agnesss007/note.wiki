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

```
<script type="text/javascript" src="js/upload.js" ></script>   <!--描述：异步上传图片—> 
<form id="infoLogoForm" method="post" enctype='multipart/form-data' action='http://avatarz-d-1286429508.cn-north-1.elb.amazonaws.com.cn/api/upload'>  <!--描述：同步上传图片-->
<form id="infoLogoForm" enctype='multipart/form-data'>  <!--描述：异步上传图片—> 

<div id="licenseBox" class="ctn-licence">
     <input type="file" id="ctn-input-file" name="upload">
</div><!--描述：异步上传图片—>

<button id="infoLogoSaveBt" class="btn btn-default cnt-save" type="button">异步上传保存</button>
<button id="logo" type="submit" class="ctn-uploadImg">同步上传保存</button>
</form>

$("#ctn-input-file").on("change", function(){
            $.ajax({
 	        url: 'http://avatarz-d-1286429508.cn-north-1.elb.amazonaws.com.cn/api/upload',
 	        type: 'POST',
 	        cache: false,
 	        data: new FormData($('#infoLogoForm')[0]),
 	        processData: false,
 	        contentType: false,
 	        dataType:"json",
 	        beforeSend: function(){
 	            uploading = true;
 	        },
 	        success : function(data) {
 	          
 	        }
 	    });
});
```
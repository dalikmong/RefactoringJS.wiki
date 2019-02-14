1. 함수 제안 

```js

 getGigMetaData: function (categoryId, depth) {
            // 선택답변 및 metadata 리셋

            // 2차카테고리 변경시 카테고리 들고올때는 전체 초기화
            if (depth == 1) {
                if (this.gigMetaData.length > 0) {
                    this.gigMetaData = [];
                }

                if (this.selectedGigData.length > 0) {
                    this.selectedGigData = [];
                }
            }


            // 3차카테고리 변경시 3차카테고리 관련 메타데이터만 삭제
            if (depth > 1) {
                if (this.gigMetaData.length > 0) {

                    var gigMetadata = [];

                    for (var i in this.gigMetaData) {
                        var metadata = this.gigMetaData[i];
                        if (typeof metadata == 'object') {
                            if (metadata.category_id == this.selectedRootCategory ||
                                metadata.category_id == this.selectedSubCategory
                            ) {
                                gigMetadata.push(metadata);
                            }
                        }
                        if (i == (this.gigMetaData.length - 1)) break;
                    }

                    // 원래 3차카테고리 관련 메타데이터가 없으면 아무것도안함.
                    if (this.gigMetaData.length != gigMetadata.length) {
                        this.gigMetaData = gigMetadata;

                        if (this.gigMetaData.length > 0) {
                            $('#gigMetadataLink' + this.gigMetaData[0].gig_metadata_id).trigger('click');
                        }
                    }
                }



                if (this.selectedGigData.length > 0) {
                    var selectedGigMetadata = [];

                    for (var i in this.selectedGigData) {
                        var gigData = this.selectedGigData[i];
                        if (typeof gigData == 'object') {

                            for (var j in this.gigMetaData) {
                                var metadata = this.gigMetaData[j];
                                if (typeof metadata == 'object') {
                                    if (gigData.metadata_id == metadata.gig_metadata_id) {
                                        selectedGigMetadata.push(gigData);
                                        break;
                                    }
                                }
                                if (j == this.gigMetaData.length - 1) break;
                            }
                        }
                        if (i == this.selectedGigData.length - 1) break;
                    }
                    this.selectedGigData = selectedGigMetadata;
                }
            }


            if (categoryId != 0) {
                var formData = {
                    type: 'seller'
                };

                $.ajax({
                    type: 'GET',
                    url: '/category/questions/' + categoryId,
                    data: formData,
                    dataType: 'json',
                    success: function (response) {
                        if (response.data.metadata.length > 0) {
                            if (gig_vue.callingPackage) {
                                response.data.metadata.forEach(function (value, key) {
                                    if (value.gig_metadata_id == 215) {
                                        response.data.metadata.splice(key, 1);
                                        return;
                                    }
                                });
                            }

                            gig_vue.gigMetaData = gig_vue.gigMetaData.concat(response.data.metadata);

                            if (gig_vue.type == 'edit' && gig_vue.isFirstTimeSetSelectedGigData == true) {
                                gig_vue.isFirstTimeSetSelectedGigData = false;
                                getSelectedGigDataByGig();
                            }

                        } else {
                            if (depth == 1) {
                                gig_vue.gigMetaData = [];
                            }
                        }
                    }
                });
            }


        },

```

첫번째 예로 이 메소드를 살펴보려 합니다 
제안사항 
```js

// 0. js에서는 === 이나 !== 으로 체크해야 정확한 체크를 할 수 있으므로 앞선 2가지 예로 truthy falsyf를 체크하기를 제안합니다.

if (categoryId != 0) {
                var formData = {
                    type: 'seller'
                };

// 1. var 사용 제한 하고 변수 사용은 const, let으로 스타일을 통일하면 좋을 것 같습니다. 

 
      // 2. $ajax 부분 비동기 통신 부분 axios를 쓰는 부분이 많으니 하나로 통일하길 제안합니다. 
      어디는 jQuery ajax를 쓰고 어디는 $ajax를 쓰는데 이런 부분이 없었으면 좋겠습니다. 
      
      // 3. 변수 + 문자열 template Literal 제안 
      url: '/category/questions/' + categoryId,
      url: `/category/questions/${categoryId}`,    
          
      // 4 parameter desturcutring     
        success: function ({data: {metadata}}) {    
          if(metadata.length>0)
              
              
      // 5. ForEach같은 부분은 고차함수를 쓸 때 arrow fn 제안 가독성 !!!
              
              metadata.forEach((value,key)=>{
                  
              })  
            
      // 6.    if(value.gig_metadata_id===215)
            
            215가 무슨 의미인지 파악하기 힘듭니다 
            이런 magicNumber 같은 상수 값들을 의미있는 변수로 미리 맵핑 시켜놓아서 관리 하길 제안합니다. 
            
            
      // 7. getGigMetaData 함수처럼 많은 분기를 다루는 함수들이 엄청 많습니다. 
            
            // 이런 부분을 함수로 빼서 관리를 하면 관리및 가독성에 더 수월할 것 같습니다. 
            if()
              initData()
            if()
               handleThirdCategoriesData
            if()
                
            if()
            
        
    
               
            
               
      //  8 if (j == this.gigMetaData.length - 1) break;         
                $.ajax({
                    type: 'GET',
                    url: '/category/questions/' + categoryId,
                    data: formData,
                    dataType: 'json',
                    success: function (response) {
                        if (response.data.metadata.length > 0) {
                            if (gig_vue.callingPackage) {
                                response.data.metadata.forEach(function (value, key) {
                                    if (value.gig_metadata_id == 215) {
                                        response.data.metadata.splice(key, 1);
                                        return;
                                    }
                                });
                            }

                            gig_vue.gigMetaData = gig_vue.gigMetaData.concat(response.data.metadata);

                            if (gig_vue.type == 'edit' && gig_vue.isFirstTimeSetSelectedGigData == true) {
                                gig_vue.isFirstTimeSetSelectedGigData = false;
                                getSelectedGigDataByGig();
                            }

                        } else {
                            if (depth == 1) {
                                gig_vue.gigMetaData = [];
                            }
                        }
                    }
                });
            }
```js

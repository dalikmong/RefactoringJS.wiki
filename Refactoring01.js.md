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



## 🐥 라이브러리에서 지정한 이미지 APP 디렉토리에 저장하고 사용하기

* use database - realm
* imagepicker에 대한 설정은 완료 되었다고 가정한다. (추후 상세 방법 포스팅)

## 📌 1. 라이브러리에서 선택한 이미지 데이터 가지고 있기

### 1-1. 이미지 데이터 추출
#### diaryRepository class

``` swift

func getImageData(info:[String : Any]) -> Data {
    let image = info[UIImagePickerControllerOriginalImage] as! UIImage
    let data = UIImageJPEGRepresentation(image, 0.7)
    return data!
}

```

### 1-2. 이미지를 선택할 때, 이미지 정보를 알 수 있는 delegate에서 파일 저장을 위한 코드 작성
#### writePage Class

``` swift

// 클래스 변수
var imageData:Data? = nil

func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [String : Any]) {
    let chosenImage = info[UIImagePickerControllerOriginalImage] as! UIImage
    imageBox.image = chosenImage
    imageBox.contentMode = .scaleAspectFill
    imageBox.clipsToBounds = true
    
    imageData = diaryRepository.getImageData(info: info) // 1-1 사용
    
    picker.dismiss(animated: true, completion: nil)
    
}

```

## 📌 2. 가지고 있던 이미지 데이터를 저장 버튼 클릭 시, 디렉토리에 저장하기

### 2-1 저장 버튼 클릭시, 저장하게 하기
#### writePage Class

``` swift
@IBAction func clickSaveButton(_ sender: UIBarButtonItem) {
    let trySaveDiary:(Bool, String) = diaryRepository.save(timeStamp: nowTimeStamp, content: writeBox.writeSpace.text, imageData: imageData)
}
```

### 2-2 이미지가 있을 때, 이미지를 저장한다.
#### diaryRepository Class

``` swift

func save(timeStamp:Double, content:String, imageData:Data?) -> (Bool, String) {
  let diary = Diary()
  var latestId = 0
  do {
    try realm.write {
      if (false == realm.isEmpty) {
        latestId = (realm.objects(Diary.self).max(ofProperty: "id") as Int?)!
        latestId += 1
        diary.id = latestId
      }
      else if (true == realm.isEmpty) {
        diary.id = latestId
      }
      // 데이터 중에 이미지가 있을 때, imageName을 id로 저장한다. ex) 1.jpeg
      if (nil != imageData) {
        diary.imageName = saveImage(data: imageData!, id: diary.id)
      }
    realm.add(diary)
    }
  }
  catch {
    log.error(message: "realm error on")
    return (false, "오류가 발생하였습니다. 메모를 복사한 후, 다시 시도해주세요.")
  }
  return (true, "저장 완료")
}

```

### 2-3 🌟 가지고 있던 image data를 디렉토리에 id와 같은 이름으로 저장한다. (관리가 편하게)
#### diaryRepository Class

``` swift
private func getDocumentsDirectory() -> URL {
    let paths = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)
    let documentsDirectory = paths[0]
    return documentsDirectory
}

private func saveImage(data:Data, id:Int) -> String {
    let imageName = "\(id)" + ".jpeg"
    let filename = getDocumentsDirectory().appendingPathComponent(imageName)
    try? data.write(to: filename)
    return imageName
}
```

## 📌 3. 저장한 사진 불러오기

### 3-1 저장했던 사진 가져오기
#### readPage Class

``` swift

func makeContentCard(date: String, content:String, imageName:String?) {
    let margen:CGFloat = 30.0
    let contentWidth = self.view.frame.size.width - (margen * 2)
    let contentHeight = self.view.frame.size.height - (margen * 4)
    
    let card = CardView(frame: CGRect(x: margen, y: margen, width: contentWidth, height: contentHeight), imageName: imageName)
    
    card.contentTextView.text = content
    card.date.text = date
    card.contentTextView.contentOffset = CGPoint.zero

    // 🌟 저장된 이미지가 있으면 이미지 파일을 찾아와서 이미지뷰에 넣어준다.
    if imageName != nil {
        card.imageSection.image = diaryRepository.findImage(imageName: imageName!)
    }
    
    self.automaticallyAdjustsScrollViewInsets = false
    self.backgroundView.addSubview(card)
}

```

### 📌 3-2 저장했던 사진 이름을 통해 찾기
#### diaryRepository Class

``` swift

func findImage(imageName:String) -> UIImage? {
    let fileManager = FileManager.default
    let imagePath = (self.getDirectoryPath() as NSString).appendingPathComponent(imageName)
    if fileManager.fileExists(atPath: imagePath){
        return UIImage(contentsOfFile: imagePath)
    }
    return nil
}

private func getDirectoryPath() -> String {
    let paths = NSSearchPathForDirectoriesInDomains(.documentDirectory, .userDomainMask, true)
    let documentsDirectory = paths[0]
    return documentsDirectory
}

```

----


* 참고
 - https://iosdevcenters.blogspot.com/2016/04/save-and-get-image-from-document.html
 - https://www.hackingwithswift.com/example-code/media/how-to-save-a-uiimage-to-a-file-using-uiimagepngrepresentation
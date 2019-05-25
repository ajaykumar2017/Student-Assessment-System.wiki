![UI Screenshot LOGO](https://www.sas.a3creators.co.in/images/sas_primages/Student.png)
***

Student Assessment System is a Mobile Application which is for the assessment of the students. <br>
**Basically it contains the following features:**

1. Students can easily give tests time to time
2. It will improve the performance of the students as it shows where the student has made his mistakes
3. If a student has any queries then they can post and it can be answered by the teachers or any students
4. There is a forum in which any students or teachers can posts their study materials
5. There will be a dashboard section in which any one can see his results of his performance in the test series and prepare materials are there also useful links are given
6. The results of the students are shown graphically, also the average performance his institutions department wise is shown


***
# The User Interface Design of the Application
***
>## **The Home Screen is designed basically by fragments and navigation drawer**
**I am adding some screen shots which will be helpful to understand the UI Design**
> ## Home screen design
![UI Screenshot 1](https://www.sas.a3creators.co.in/images/sas_primages/1.jpeg)

***

> ## **Navigation Drawer Look**
![UI Screenshot 2](https://www.sas.a3creators.co.in/images/sas_primages/2.jpeg)
> ## DashBoard Fragment Look
![UI Screenshot 3](https://www.sas.a3creators.co.in/images/sas_primages/3.jpeg)
> ## Test Series Fragment Look
![UI Screenshot 5](https://www.sas.a3creators.co.in/images/sas_primages/5.jpeg)
> ## Doubts Fragment Look
![UI Screenshot 4](https://www.sas.a3creators.co.in/images/sas_primages/4.jpeg)


***
**# Library Used**
***
## **gradle:app module**
`implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'com.android.support.test:runner:1.0.2'
    androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
    implementation 'com.android.support:design:28.0.0'
    implementation 'com.android.support:support-v4:28.0.0'
    implementation 'com.android.support:cardview-v7:28.0.0'
    implementation 'cc.cloudist.acplibrary:library:1.2.1'
    implementation 'com.android.volley:volley:1.1.1'
    implementation 'de.hdodenhof:circleimageview:3.0.0'
    implementation 'com.theartofdev.edmodo:android-image-cropper:2.7.0'
    implementation 'com.android.support:recyclerview-v7:28.0.0'
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
    implementation 'com.mindorks.android:prdownloader:0.4.0'
    implementation 'com.github.PhilJay:MPAndroidChart:v2.2.4'`
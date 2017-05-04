 # Seminar-UDPT Agular 2 


## Sơ Lược về Angular 2

* Là một mã nguồn mở sử dụng Javascript Framework.
* Angular 2 đơn giản và dễ hiểu hơn Angular 1.
* Cấu trúc code cũng được đơn giản hóa rất nhiều.
* Sử dụng để xây dựng các ứng dụng phía Client.
* Angular sử dụng TypeScript là ngôn ngữ chính để phát triển ứng dụng Angular.(Bởi vậy không còn gọi là AngularJs mà gọi là Angular vì có thể sử dụng 3 ngôn ngữ :Typescript, Javascript and Dart.)
* **TypeScript** là gì?
  TypeScript là một ngôn ngữ mã nguồn mở miễn phí hiện đang được phát triển và bảo trì bởi Microsoft. Nó là tập cha của JavaScript, với các bổ sung các tuỳ chọn kiểu tĩnh và lớp trên cơ sở lập trình hướng đối tượng cho ngôn ngữ này. Anders Hejlsberg, kiến trúc sư ngôn ngữ C# và là người tạo ra ngôn ngữ Delphi và Turbo Pascal đã tham gia phát triển TypeScript. TypeScript có thể sử dụng để phát triển ứng dụng chạy phía client, hay phía server (Node.js)
TypeScript được thiết kế để phát triển ứng dụng lớn và được biến đổi - biên dịch sang JavaScript. Vì TypeScript là tập cha của JavaScript nên bất kì chương trình JavaScript nào đã có cũng đều là chương trình TypeScript hợp lệ.
TypeScript hỗ trợ định nghĩa các file chứa thông tin kiểu của các thư viện JavaScript, giống như các file header của C/C++ mô tả cấu trúc của các file object. Điều này cho phép các chương trình khác sử dụng các giá trị được định nghĩa trong các file giống như các thực thể TypeScript được định kiểu tĩnh. Đó là các file header hãng thứ ba (third-party) cho các thư viện thông dụng như jQuery, MongoDB, D3.js. Các file header cho các module cơ bản cho Node.js cũng có sẵn cho phép phát triển chương trình Node.js bằng TypeScript.


**Cài đặt**
* cài đặt nodejs.
* Tạo thư mục để chứa project và clone QuickStart Seed về!`https://github.com/angular/quickstart`
* QuickStart này đã bao gồm những cài đặt cần thiết cho viết phát triển ứng dụng ở Local bao gồm cả các công cụ dịch TypeScript ra JavaScript để có thể chạy trên mọi nền web.Chúng ta chỉ cần npm install và bắt đầu phát triển ứng dụng.

**Cấu Trúc của một ứng dụng Angular**!![i](http://i.imgur.com/pYwjLDy.png) 

**Module**
* Mỗi ứng dụng Angular có ít nhất 1 lớp Angular module, Tên là AppModule.
* Một Angular module là 1 lớp với @NgModule decorator. 

 
 > import { NgModule }      from '@angular/core';  


>  import { BrowserModule } from '@angular/platform-browser';  

>  
>  @NgModule({ 

>   imports:      [ BrowserModule ], 

>   providers:    [ Logger ],  

>   declarations: [ AppComponent ],  

>   exports:      [ AppComponent ],   

>   bootstrap:    [ AppComponent ]  

> })    

> _export class AppModule { } 
  
**Component** 

* Là thành phần quan trọng nhất của Angular. Có chức năng chính là điều khiển View. 
* Định nghĩa logic trong component thông qua 1 class, class này sẽ tương tác với view thông qua các thuộc tính của Api và các phương thức. 
  
**Template** 

* Được định nghĩa trong component để định nghĩa View. 
* Sử dung những nguyên tố cơ bản của HTML như h1 và các Angular's Syntax như {{var}},*ngFor,..
* Trong template của component này có thể thể hiện component khác dùng tag <selector></selector> nên có thể tạo ra nhiều mối quan hệ kế thừa.
* Có thể dùng TemplateUrl để đưa dường dẫn của template thay vì viết trực tiếp.
* Ví dụ : 
 
`<h3>Important Works</h3>` 
 
`<div class="grid grid-pad">` 
 
  `<a *ngFor="let worklist of worklists" [routerLink]="['/detail', worklist.id]"  class="col-1-4">` 
 
    `<div class="module worklist">` 
 
     `<span class ="badge"> <h4>{{worklist.name}}</h4></span>` 
 
    `</div>` 
 
  `</a>` 
 
  `<work-search></work-search>` 
 
`</div>` 
 
**MetaData** 

* Chỉ cho Angular  cách vào 1 lớp.
* Ví dụ TemplateUrl một trong những config cho @component có tác dụng dẫn liên kết dến template. Template,Component,MetaData cùng mô tả ra 1 view. 

**DataBinding** 
* Binding dạng truyền biến. 

`<li>{{hero.name}}</li> `

`<hero-detail [hero]="selectedHero"></hero-detail> `

`<li (click)="selectHero(hero)"></li> `

* Two-way data binding. 
 
`<input [(ngModel)]="hero.name">` 
 
**Directive** 

* Buildt-in Directive : 
 
`<li *ngFor="let hero of heroes"></li> `

`<hero-detail *ngIf="selectedHero"></hero-detail> ` 
 
**Service** 
 
* Gồm tất cả những gì cần thiết để component sử dụng. 

 
`import { Injectable } from '@angular/core'; `

`import { Http }       from '@angular/http'; `

`import { Observable }     from 'rxjs/Observable'; `

`import 'rxjs/add/operator/map'; `

`import { WorkList }           from './worklist'; `

`@Injectable() `

`export class WorkSearchService { `

  `constructor(private http: Http) {} `

  `search(term: string): Observable<WorkList[]> { `

    `return this.http `

               `.get(`app/worklists/?name=${term}`) `

               `.map(response => response.json().data as WorkList[]); `

  `} `

`} ` 
# Tóm Lại Tổng Thể Chương Trình 

* App.module.ts dùng để chứa tất cả khai báo và liên kết Component với nhau mà những module sẽ sử dụng,Routing cho chương trình. 

* Các xxx.component.ts chứa lõi chương trình bao gồm việc thiết lập view thông qua gọi các class sau đó truyền tham số vào view.  

* Các Service để cho component gọi các phương thức dễ dàng và các service hỗ trợ Data acess từ Web API.












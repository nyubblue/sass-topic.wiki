1. fr unit (Đơn vị fr (hay phân số)) : Một đơn vị fr đơn mô tả một phần của nhiều phần mà chúng ta chia đều nó.
ex: repeat(4, 1fr) => chia 4 cột và mỗi column sẽ là một column của grid css

2. Các đặc tính chính của SASS :
- vảiables
- nesting
- oparaters: + - * / 
- partials and imports : tách phần và import nhiều nơi
- Mixins  : để sử dụng lại các mảnh của code CSS
- Function : tương tự mixins , với khác biệt đó là nó sinh ra một giá trị mà có thể được sử dụng.
- Extends : để tạo các selectors kế thừa để làm common sử dụng nhiều nơi.
3. variables :  sử dụng dấu $ phía trước
4. sử dụng dấu & để đại diện cho thành phần hiện tại đang đứng trong nó.
5. Mixins:
  @mixins namemixin {
	&::after {
		clear: both;
		display: table;
	}
  }
  
 Sử dụng: @include namemixin;
 
 Trường hợp có sử dụng arguments:
   @mixins namemixin($col) {
	&::after {
		clear: both;
		display: table;
		color: $col;
	}
  }
  
  Sử dụng : @include namemixin($color-green);
  
  6. Function:
	@function divide($a, $b) {
	return $a/$b;
	}
	
	Sử dụng : width : divide(6, 3)*1px;
	
7. Placeholder in sass:
%btn-placeholder {
display: inline-block;
width: $width-buttn;
@include style-link-text($color-yellow);
}

8. extends trong sass:
$:link {
	@extends %btn-placeholder;
}


9. Tạo project using sass :
- npm init
- npm install node-sass --save-dev
=> check package.json có "devDependencies": { "node-sass" : "^4.5.3" }
- để sử dụng jquery trong đó dùng : npm install jquery --save

9. Setting compile sass at local
- add 1 folder "sass" at directory
- at package.json adđ: 
 "script": {
	"compile:sass" : "node-sass sass/main.scss css/style.css -w" }
	
=> với script "node-sass sass/main.scss css/style.css" có thể chạy ở terminal để complie scss to css and -w tương ứng với watching



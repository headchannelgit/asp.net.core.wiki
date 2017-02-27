



#### Minifying JS

- Na potrzeby tego punktu utwórz jakis plik js (np site.js), dodaj go do _Layout

```javascript
var MODULE = (function () {
	var my = {},
		privateVariable = 1;

	function privateMethod() {
		// ...
	}

	my.moduleProperty = 1;
	my.moduleMethod = function () {
		// ...
	};

	return my;
}());
```

- Dodaj package.json (npn configuration file) i zmodyfikuj

```json
"devDependencies": {
	"gulp": "~3.9.1",
	"gulp-uglify": "~2.0.1"
  }
```

- Dodaj gulpFile.js Gulp Configuration file i go zmodyfikuj

```javascript
var gulp = require('gulp');
var uglify = require("gulp-uglify");

gulp.task('minify', function () {
	return gulp.src("wwwroot/js/*.js")
			.pipe(uglify())
			.pipe(gulp.dest("wwwroot/lib/_app"))
});
```

- uruchom w cmd gulp minify i pokaz ze w wwwroot/lib pojawił się folder _app

- Prawym przyciskiem na guplfile.js i uruchom task runner explorer, odwież liste tasków, ustaw minify jako after build

- Dodaj tag helper "Environment" do _layout

```html
	<environment names="Development">
		<script src="~/js/site.js"></script>
	</environment>
	<environment names="Production">
		<script src="~/lib/_app/site.js"></script>
	</environment>
```

- Zmien ASPNETCORE_ENVIRONMENT na Production

> Możesz mieć tu problem z DI dla DebugMailService

- Dla angulara trzeba użyć dodatkowo gulp-ng-annotate

Package.json

```json
"gulp-ng-annotate": "~2.0.0"
```

gulpfile.js

```javascript
var gulp = require('gulp');
var uglify = require("gulp-uglify");
var ngAnnotate = require("gulp-ng-annotate")

gulp.task('minify', function () {
	return gulp.src("wwwroot/js/*.js")
			.pipe(ngAnnotate())
			.pipe(uglify())
			.pipe(gulp.dest("wwwroot/lib/_app"))
});
```

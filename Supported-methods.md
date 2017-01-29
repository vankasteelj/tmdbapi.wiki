```js
tmdb.account.details()

tmdb.account.lists({account_id: ''}) // optional: account_id

tmdb.account.favorite.movies({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.favorite.tv({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.favorite.edit({account_id: '', media_type: '', media_id: '', favorite: ''}) // optional: account_id

tmdb.account.rated.movies({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.rated.tv({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.rated.episodes({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.watchlist.movies({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.watchlist.tv({account_id: '', sort_by: ''}) // optional: account_id, sort_by

tmdb.account.watchlist.edit({account_id: '', media_type: '', media_id: '', watchlist: ''}) // optional: account_id

tmdb.authentication.token.new()

tmdb.authentication.token.validate_with_login({username: '', password: '', request_token: ''})

tmdb.authentication.session.new({request_token: ''})

tmdb.authentication.guest_session.new()

tmdb.certification.movie()

tmdb.certification.tv()

tmdb.changes.movie({start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.changes.tv({start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.changes.person({start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.collection.details({collection_id: ''})

tmdb.collection.images({collection_id: ''})

tmdb.company.details({company_id: ''})

tmdb.company.movies({company_id: ''})

tmdb.configuration()

tmdb.credits({credit_id: ''})

tmdb.discover.movie({region: '', sort_by: '', certification_country: '', certification: '', include_adult: '', include_video: '', page: '', primary_release_year: '', with_cast: '', with_crew: '', with_companies: '', with_genres: '', with_keywords: '', with_people: '', year: '', without_genres: '', with_release_type: '', with_original_language: ''}) // optional: region, sort_by, certification_country, certification, certification.lte, include_adult, include_video, page, primary_release_year, primary_release_date.gte, primary_release_date.lte, release_date.gte, release_date.lte, vote_count.gte, vote_count.lte, vote_average.gte, vote_average.lte, with_cast, with_crew, with_companies, with_genres, with_keywords, with_people, year, without_genres, with_runtime.gte, with_runtime.lte, with_release_type, with_original_language

tmdb.discover.tv({sort_by: '', first_air_date_year: '', page: '', timezone: '', with_genres: '', with_networks: '', without_genres: '', include_null_first_air_dates: '', with_original_language: ''}) // optional: sort_by, air_date.gte, air_date.lte, first_air_date.gte, first_air_date.lte, first_air_date_year, page, timezone, vote_average.gte, vote_count.gte, with_genres, with_networks, without_genres, with_runtime.gte, with_runtime.lte, include_null_first_air_dates, with_original_language

tmdb.find({external_id: '', external_source: ''})

tmdb.genres.movie()

tmdb.genres.tv()

tmdb.genres.getMovies({genre_id: '', include_adult: '', sort_by: ''}) // optional: include_adults, sort_by

tmdb.guest_session.rated.movies({guest_session_id: '', sort_by: ''}) // optional: sort_by

tmdb.guest_session.rated.tv({guest_session_id: '', sort_by: ''}) // optional: sort_by

tmdb.guest_session.rated.episodes({guest_session_id: '', sort_by: ''}) // optional: sort_by

tmdb.jobs()

tmdb.keywords.details({keyword_id: ''})

tmdb.keywords.movies({keyword_id: '', include_adult: ''}) // optional: include_adults

tmdb.list.details({list_id: ''})

tmdb.list.item_status({list_id: '', movie_id: ''})

tmdb.list.create({name: '', description: '', language: ''})

tmdb.list.add({list_id: '', media_id: ''})

tmdb.list.remove({list_id: '', media_id: ''})

tmdb.list.clear({list_id: '', confirm: ''})

tmdb.movie.details({movie_id: ''})

tmdb.movie.account_states({movie_id: ''})

tmdb.movie.alternative_titles({movie_id: '', country: ''}) // optional: country

tmdb.movie.changes({movie_id: '', start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.movie.credits({movie_id: ''})

tmdb.movie.images({movie_id: '', include_image_language: ''}) // optional: include_image_language

tmdb.movie.keywords({movie_id: ''})

tmdb.movie.release_dates({movie_id: ''})

tmdb.movie.videos({movie_id: ''})

tmdb.movie.translations({movie_id: ''})

tmdb.movie.recommendations({movie_id: ''})

tmdb.movie.similar({movie_id: ''})

tmdb.movie.reviews({movie_id: ''})

tmdb.movie.lists({movie_id: ''})

tmdb.movie.rate({movie_id: '', value: ''})

tmdb.movie.unrate({movie_id: ''})

tmdb.movie.latest()

tmdb.movie.now_playing({region: ''}) // optional: region

tmdb.movie.popular({region: ''}) // optional: region

tmdb.movie.top_rated({region: ''}) // optional: region

tmdb.movie.upcoming({region: ''}) // optional: region

tmdb.network({network_id: ''})

tmdb.person.info({id: ''})

tmdb.person.movie_credits({id: ''})

tmdb.person.tv_credits({id: ''})

tmdb.person.credits({id: ''})

tmdb.person.external_ids({id: ''})

tmdb.person.images({id: ''})

tmdb.person.tagged_images({id: ''})

tmdb.person.changes({id: '', start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.person.latest()

tmdb.person.popular()

tmdb.review({review_id: ''})

tmdb.search.company({query: ''})

tmdb.search.collection({query: ''})

tmdb.search.keyword({query: ''})

tmdb.search.movie({query: '', include_adult: '', region: '', year: '', primary_release_year: ''}) // optional: include_adult, region, year, primary_release_year

tmdb.search.multi({query: '', include_adult: '', region: ''}) // optional: include_adult, region

tmdb.search.person({query: '', include_adult: '', region: ''}) // optional: include_adult, region

tmdb.search.tv({query: '', first_air_date_year: ''}) // optional: first_air_date_year

tmdb.timezones()

tmdb.tv.details({tv_id: ''})

tmdb.tv.account_states({tv_id: ''})

tmdb.tv.alternative_titles({tv_id: ''})

tmdb.tv.changes({tv_id: '', start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.tv.content_ratings({tv_id: ''})

tmdb.tv.credits({tv_id: ''})

tmdb.tv.external_ids({tv_id: ''})

tmdb.tv.images({tv_id: ''})

tmdb.tv.keywords({tv_id: ''})

tmdb.tv.recommendations({tv_id: ''})

tmdb.tv.similar({tv_id: ''})

tmdb.tv.translations({tv_id: ''})

tmdb.tv.videos({tv_id: ''})

tmdb.tv.rate({tv_id: '', value: ''})

tmdb.tv.unrate({tv_id: ''})

tmdb.tv.latest()

tmdb.tv.airing_today()

tmdb.tv.on_the_air()

tmdb.tv.popular()

tmdb.tv.top_rated()

tmdb.tv.season.details({tv_id: '', season: ''})

tmdb.tv.season.changes({season_id: '', start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.tv.season.account_states({tv_id: '', season: ''})

tmdb.tv.season.credits({tv_id: '', season: ''})

tmdb.tv.season.external_ids({tv_id: '', season: ''})

tmdb.tv.season.images({tv_id: '', season: '', include_image_language: ''}) // optional: include_image_language

tmdb.tv.season.videos({tv_id: '', season: ''})

tmdb.tv.episode.details({tv_id: '', season: '', episode: ''})

tmdb.tv.episode.changes({episode: '', start_date: '', end_date: ''}) // optional: start_date, end_date

tmdb.tv.episode.account_states({tv_id: '', season: '', episode: ''})

tmdb.tv.episode.credits({tv_id: '', season: '', episode: ''})

tmdb.tv.episode.external_ids({tv_id: '', season: '', episode: ''})

tmdb.tv.episode.images({tv_id: '', season: '', episode: '', include_image_language: ''}) // optional: include_image_language

tmdb.tv.episode.rate({tv_id: '', season: '', episode: '', value: ''})

tmdb.tv.episode.unrate({tv_id: '', season: '', episode: ''})

tmdb.tv.episode.videos({tv_id: '', season: '', episode: ''})
```


This help was generated using:
```js
var BASEPATH = "D:"; // <- here goes the base path were to write "logs.js"
var _ = require('underscore'), fs = require('fs'), path = require('path');
var methods = require('./methods.json')
_.each(methods, function(content, name) {
    var args_in_url = [], optionals = [];
    var find_args_in_url = function() {
        var match = methods[name].url.match(/\:\w+[\/?]/g)
        if (match !== null) {
            for (var i = 0; i < match.length; i++) {
                args_in_url.push(match[i].replace(/\:|\/|\?|\~/g, ''));
            }
        }
        var match = (methods[name].url + '~').match(/\:\w+[\~]/g);
        if (match !== null) {
            for (var i = 0; i < match.length; i++) {
                var arg = match[i].split(':').pop().replace('~', '');
                if (arg.indexOf('/') !== -1) return;
                args_in_url.push(arg);
            }
        }
        _.each(methods[name].body, function (c, n) {
            args_in_url.push(n);
        });
    };
    var find_fields = function () {
        var match = methods[name].url.match(/(\?|\&)\w+\=/g);
        if (match !== null) {
            for (var i = 0; i < match.length; i++) {
                args_in_url.push(match[i].replace(/\?|\&|=/g, ''));
            }
        }
    };
    var find_optionals = function () {
        if (methods[name].optional && methods[name].optional.length > 0) {
            optionals = methods[name].optional;
        }
    };
    find_args_in_url();
    find_fields();
    find_optionals();
    var args = args_in_url.length > 0 ? args_in_url.join(': \'\', ') + ': \'\'' : '';
    var line = 'tmdb' + name.replace(/\//g, '.') + '({' + args + '})';
    if (optionals.length > 0) line += ' // optional: ' + optionals.join(', ');
    line = line.replace('{}', '');
    fs.appendFileSync(path.join(BASEPATH, 'logs.js'), '\n\n' + line);
});
```
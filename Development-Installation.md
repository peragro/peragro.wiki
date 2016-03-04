**First install [Peragro-AT](https://github.com/peragro/peragro-at)**


	git clone https://github.com/peragro/peragro-index.git
	git clone https://github.com/peragro/django-project.git
	git clone https://github.com/peragro/peragro-rest.git
	#git clone https://github.com/peragro/peragro-test-files.git

	cd peragro-at
	python setup.py develop
	cd ..

	cd peragro-index
	python setup.py develop
	cd ..

	cd django-project
	python setup.py develop
	cd ..

	cd peragro-rest
	python setup.py develop

	python manage.py syncdb --noinput
        python manage.py schemamigration django_project --auto
	python manage.py migrate --noinput
	python manage.py createsuperuser

	python manage.py runserver

	#cd ..
	#pt a /tmp/peragro peragro-test-files/




or to expose it publically

    python manage.py runserver 0.0.0.0:8080
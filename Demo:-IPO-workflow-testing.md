# Welcome to the phnmnl_IPO_workflow wiki!

This is a full run through steps to test locally the IPO workflow (peak picking and retention time correction + grouping optimization) with wft4galaxy api.

---
This demo assumes that you have an installed and functional Kubernetes/Minikube/Helm environment as a prerequisite.  
You can go see the [PhenoMeNal documentation](https://github.com/phnmnl/phenomenal-h2020/wiki/QuickStart-Installation-for-Local-PhenoMeNal-Workflow) for details, or [my gist](https://gist.github.com/gabrielctn/7f5e586fe0a900a879591dabe1fc26ca) for quicker start. 

---

## Set up the local PhenoMeNal Galaxy environment on Minikube

**Check out the galaxy-k8s repo (branch develop)**  
```
git clone https://github.com/phnmnl/container-galaxy-k8s-runtime 
cd container-galaxy-k8s-runtime`  
```

**Start minikube**  
```
minikube start
```

**Configure helm**  
```
helm init
helm repo add galaxy-helm-repo https://pcm32.github.io/galaxy-helm-charts
```

**Reconfigure docker to use minikube docker daemon**  
```
eval $(minikube docker-env)
# to undo this just add -u
# eval $(minikube docker-env -u)
```

**Build your container**  
```
docker build -t galaxy-test .
```

**Since the latest version of kubernetes (v0.26.1) you need to set an admin role otherwise no job can be launched**  
```
kubectl create clusterrolebinding add-on-cluster-admin --clusterrole=cluster-admin --serviceaccount=default:default
```

**Run helm install (change development_folder at convenience). Admin password has to be minimum 6 characters**  
```
helm install --set galaxy_image="galaxy-test", galaxy_image_registry="", development_folder="/hosthome/user/path/to/container-galaxy-k8s-runtime", pv_minikube="yes", galaxy_admin_email="gcretin@ipb-halle.de", galaxy_admin_password="admin1", galaxy_api_key="qwertyuio" galaxy-helm-repo/galaxy
```

## Run the workflow  

**Prepare the working environment**  

```
git clone https://github.com/gabrielctn/phnmnl_IPO_workflow.git
cd phnmnl_IPO_workflow
mkdir output
chmod a+x ./scripts/run_IPO_workflow.r 
```


**Install the Metabolights Downloader container from PhenoMeNal (Pierrick Roger - CEA)**  
```
docker pull container-registry.phenomenal-h2020.eu/phnmnl/mtbls-dwnld
```

**Download a Metabolights study**  
```
docker run -v /home/user/workdir/studies/:/studies container-registry.phenomenal-h2020.eu/phnmnl/mtbls-dwnld -a -o /studies MTBLS117
```

**Install isa2w4m container from PhenoMeNal (Convert ISA-tab into 3 files: sample metadata, variable metadata, sample x variable matrix)**  
```
docker pull container-registry.phenomenal-h2020.eu/phnmnl/isa2w4m
```

The working directory should look like:  
```
work_dir
    |_ output (to build)  
    |_ studies  
    |      |_ MTBLS117  
    |_ template  
    |      |_ baseline_ipo.ga  
    |      |_ ipo_workflow.ga  
    |_ python  
    |      |_ simple_comp.py  
    |_ scripts   
	   |_ run_ipo_workflow.R  
           |_ run_ipo_on_several_studies.sh
```

Get the current galaxy api key from the interface in your browser in the "User" -> "Settings" -> "Manage API key" page.  

### Run the script  

Make sure to adapt the galaxy api key and url with your own to point out to your PhenoMeNal Galaxy instance.  
```
$ scripts/run_ipo_workflow.R \
      study_path="studies"\
      study_name="MTBLS117"\
      ga_file_template="template/ipo_workflow.ga"\
      output_path="output"\
      log_file="MTBLS117_logs.csv"\
      galaxy_url="http://192.168.99.100:30700"\
      galaxy_key="c3dc2a5d3aefa6dbf3ab459095b4498d"
```

## Output  

The API does not compare the resulting files with expected ones
```
----------------------------------------------------------------------
Ran 1 test in 1600.722s

OK
2018-05-12 19:30:31,667 [wft4galaxy.app.runner] [DEBUG]  wft4galaxy.run_tests exiting with code: 0
```

The results will appear in the registered histories on Galaxy (browser) and on the "results" folder locally, in the folder "output".  
Example with MTBLS217:  
```
# assay NEG
$ ls output/MTBLS117/a_mtbls117_DIMS_NEG_mass_spectrometry/results/ipo/
best_xcmsSet.RData  ipo4xcmsSet.log.txt             IPO_parameters4xcmsSet.tsv  run_instrument_infos.tsv
ipo4retcor.log.txt  IPO_parameters4retcorGroup.tsv  resultPeakpicking.RData
# assay POS
$ ls output/MTBLS117/a_mtbls117_DIMS_POS_mass_spectrometry/results/ipo/
best_xcmsSet.RData  ipo4xcmsSet.log.txt             IPO_parameters4xcmsSet.tsv  run_instrument_infos.tsv
ipo4retcor.log.txt  IPO_parameters4retcorGroup.tsv  resultPeakpicking.RData

```


ENTROPY=$(shell date +"%F-%H-%M-%S-%N")

$(info --> INFO: List of goals: $(MAKECMDGOALS))

SHELL = /usr/bin/env bash -o pipefail
.SHELLFLAGS = -ec
# Set the default target
.DEFAULT_GOAL := help

TOP_DIR := $(abspath $(dir $(abspath $(lastword $(MAKEFILE_LIST)))))
BASE=$(CURDIR)

TOOLS ?= $(CURDIR)/tools
USER_BUNDLES_DIR ?= $(TOP_DIR)/user-bundles


ARCH_QUERY := $(shell uname -m)
ifeq ($(ARCH_QUERY), x86_64)
	ARCH := amd64
else ifeq ($(ARCH_QUERY),$(filter $(ARCH_QUERY), arm64 aarch64))
	ARCH := arm64
else
	ARCH := $(ARCH_QUERY)
endif

# i.e Darwin / Linux
UNAME := $(shell uname)
# Lowercase - sane version
OS := $(shell echo "$(UNAME)" | tr '[:upper:]' '[:lower:]')

EDAADM_VERSION ?= v5.0.0
EDAADM_SRC ?= https://github.com/nokia-eda/edaadm/releases/download/$(EDAADM_VERSION)/edaadm-$(OS)-$(ARCH)

# Number of workers to use in bundle save operations (half of online CPUs, nproc/2)
WORKERS ?= $(shell echo $$(($$(nproc)/2)))

# Fake location to force the user to provide it
ifdef EDAADM
EDAADM := $(realpath $(EDAADM))
else
EDAADM ?= $(TOOLS)/edaadm-$(EDAADM_VERSION)
endif

INSECURE_REGISTRY ?= 1

## Curl options:
CURL_OPTS ?= --fail --show-error --location
CURL ?= curl --silent $(CURL_OPTS)
# use the standard progress meter
CURL_PM ?= curl $(CURL_OPTS)
# use the progress bar instead of the meter - does weird things in output if there are multiple redirects/hops
CURL_PB ?= curl $(CURL_OPTS) --progress-bar

TALOS_IMAGER_IMG ?= ghcr.io/siderolabs/imager:v1.14.6

# This is the parent directory where we store/load everything for this Makefile
OUTPUT_DIR ?= $(TOP_DIR)/eda-cargo

ifdef EDA_CORE_REL
$(error "[ERROR] Please use EDA_CORE_VERSION instead")
endif

EDA_CORE_VERSION ?= 26.8.3
EDA_CORE_MAJOR := $(word 1,$(subst ., ,$(EDA_CORE_VERSION)))
EDA_CORE_MINOR := $(word 2,$(subst ., ,$(EDA_CORE_VERSION)))

EDA_APPS_VERSION ?= 26.8.3

# The user did not provide a K8S_VERSION, based on the EDA_CORE_VERSION we will set it to the appropriate version
ifndef K8S_VERSION
ifneq ($(filter $(EDA_CORE_MAJOR),24 25),)
K8S_VERSION := 1.34.1
else ifeq ($(EDA_CORE_MAJOR).$(EDA_CORE_MINOR),26.4)
K8S_VERSION := 1.34.1
else
K8S_VERSION := 1.37.1
endif
endif

EDA_ASSETS_IMAGE_CACHE ?= $(TOP_DIR)/eda-assets-image-cache-5-0-0.yaml

B64_ASSET_HOST_REGISTRY_USERNAME ?= $(B64_ASSET_HOST_ARTIFACTS_USERNAME)
B64_ASSET_HOST_REGISTRY_PASSWORD ?= $(B64_ASSET_HOST_ARTIFACTS_PASSWORD)
ASSET_HOST_GIT_SCHEME ?= https
ASSET_HOST_ARTIFACTS_SCHEME ?= https
UNIFIED_ASSET_HOST_GIT_ORG_NAME ?= eda
# Maintain backwards compatibility for old variable that has a typo
ASSET_HOST_ARITFACTS_SCHEME ?= $(ASSET_HOST_ARTIFACTS_SCHEME)

# The _BUNDLES variables are lists of the names of the bundle files without the yaml extension
ALL_BUNDLES := $(basename $(notdir $(wildcard $(TOP_DIR)/*.yaml)))

CONNECT_BUNDLES := $(basename $(notdir $(wildcard $(TOP_DIR)/eda-bundle-connect-*.yaml $(TOP_DIR)/eda-bundle-k8s-client-provider-*.yaml $(TOP_DIR)/eda-bundle-openstack-client-provider-*.yaml)))
EXPORTER_BUNDLES := $(basename $(notdir $(wildcard $(TOP_DIR)/eda-bundle*-exporter-*.yaml $(TOP_DIR)/eda-bundle*-write-*.yaml $(TOP_DIR)/eda-bundle-snmp-traps-*.yaml $(TOP_DIR)/eda-bundle-netbox-*.yaml)))
IMPORTER_BUNDLES := $(basename $(notdir $(wildcard $(TOP_DIR)/eda-bundle*-importer-*.yaml)))
NOTIFICATION_BUNDLES := $(basename $(notdir $(wildcard $(TOP_DIR)/eda-bundle*-notifier-*.yaml $(TOP_DIR)/eda-bundle-pagers*.yaml $(TOP_DIR)/eda-bundle-pager-duty-*.yaml $(TOP_DIR)/eda-bundle-service-now-*.yaml $(TOP_DIR)/eda-bundle-snow*.yaml)))
SIM_BUNDLES := $(basename $(notdir $(wildcard $(TOP_DIR)/eda-bundle-sim-*.yaml)))
USER_BUNDLES := $(basename $(notdir $(wildcard $(USER_BUNDLES_DIR)/*.yaml)))

# Build the save/load targets names that we want to be as default
DEFAULT_BUNDLES=

DEFAULT_BUNDLES += eda-bundle-core-$(subst .,-,$(EDA_CORE_VERSION))
DEFAULT_BUNDLES += eda-bundle-apps-$(subst .,-,$(EDA_APPS_VERSION))

# Talos + Kubernetes bundle selected for this release (K8S_VERSION follows EDA_CORE_VERSION)
K8S_BUNDLE := eda-bundle-talos-1-14-6-k8s-$(subst .,-,$(K8S_VERSION))

# Rook/Ceph storage bundle for the current release
STORAGE_BUNDLE := eda-bundle-storage-3-0-0

ifndef SKIP_DEFAULT_BUNDLES
DEFAULT_BUNDLES += $(K8S_BUNDLE)
DEFAULT_BUNDLES += eda-bundle-tools-3-0-0
DEFAULT_BUNDLES += $(STORAGE_BUNDLE)
DEFAULT_BUNDLES += eda-bundle-metallb-0-13-7
DEFAULT_BUNDLES += eda-bundle-metallb-0-13-12
DEFAULT_BUNDLES += eda-bundle-metallb-0-16-1
endif

## Macros
define check-if-var-is-defined
{	\
	if [[ -z "$($1)" ]]; then echo "[ERROR] - $1 is not defined!" && exit 1; fi;\
}
endef

define does-command-exist
{	\
	location=$$(command -v $1)												;\
	if [[ $$? -ne 0 ]] ; then												 \
		echo "--> [ERROR] $1 could not be found, please use $2=<path>"		;\
		exit 1																;\
	else																	 \
		echo "--> INFO: Using $2=$${location}"								;\
	fi																		;\
}
endef

define download-bin
    $(info --> INFO: Downloading $(2))
	if test ! -f $(1); then $(CURL) -o $(1) $(2) >/dev/null && chmod a+x $(1); fi
endef


# $1 is the name of the target for which to create a save-$1 and load-$1 target
# $2 is the path to the bundle.yaml file for the operation
define gen-targets
.PHONY: save-$1
save-$1: | $(OUTPUT_DIR) $(EDAADM)
	@if [[ ! -f "$(2)" ]]; then (echo "--> [ERROR] The bundle file: $2 does not exist!" & exit 1); fi
	@{	\
		START=$$(date +%s)					;\
		echo "--> [SAVE] $1"				;\
		to=$(OUTPUT_DIR)/$(1)				;\
		mkdir -p  $$$${to}					;\
		$(EDAADM) bundle save				 \
		-w $(WORKERS)						 \
		-f $(2)								 \
		-t $$$${to}							;\
		echo "--> [SAVE] Saved to $$$${to}"	;\
	}

.PHONY: load-$1
load-$1: | $(OUTPUT_DIR) $(EDAADM) check-load-params
	@if [[ ! -f "$(2)" ]]; then (echo "--> [ERROR] The bundle file: $2 does not exist!" & exit 1); fi
	@{	\
		if [[ -z "$(ASSET_HOST)" ]]; then																								 \
			export _ASSET_HOST_ARTIFACTS=$(ASSET_HOST_ARTIFACTS)																		;\
			export _ASSET_HOST_GIT=$(ASSET_HOST_GIT)																					;\
			export _ASSET_HOST_REGISTRY=$(ASSET_HOST_REGISTRY)																			;\
		else																															 \
			export _ASSET_HOST_ARTIFACTS="$(ASSET_HOST_ARTIFACTS_SCHEME)://$(ASSET_HOST)/artifacts-upload"								;\
			export _ASSET_HOST_GIT=$(ASSET_HOST_GIT_SCHEME)://$(ASSET_HOST)/git/$(UNIFIED_ASSET_HOST_GIT_ORG_NAME)						;\
			export _ASSET_HOST_REGISTRY=$(ASSET_HOST)																					;\
		fi																																;\
		echo "--> [LOAD] $1"																											;\
		from=$(OUTPUT_DIR)/$(1)																											;\
		if [[ ! -d $$$${from}  ]]; then 																								 \
			echo "[ERROR] $$$${from} does not exist!"																					;\
			echo "        did you run save-$(1) ?"																						;\
			exit 1																														;\
		fi 																																;\
		dest_auth=$(OUTPUT_DIR)/.dest-auth-$1.yaml																						;\
		trap 'rm -f "$$$${dest_auth}"' EXIT																								;\
		reg_insecure=false																												;\
		if [[ "$(INSECURE_REGISTRY)" == "1" ]]; then reg_insecure=true; fi																;\
		EDAADM_B64_INPUT=true																											 \
		EDAADM_REGISTRY="$$$${_ASSET_HOST_REGISTRY}"																					 \
		EDAADM_REGISTRY_USER="$(B64_ASSET_HOST_REGISTRY_USERNAME)"																		 \
		EDAADM_REGISTRY_PASS="$(B64_ASSET_HOST_REGISTRY_PASSWORD)"																		 \
		EDAADM_REGISTRY_INSECURE=$$$${reg_insecure}																						 \
		EDAADM_REPOSERVER="$$$${_ASSET_HOST_GIT}"																						 \
		EDAADM_REPOSERVER_USER="$(B64_ASSET_HOST_GIT_USERNAME)"																			 \
		EDAADM_REPOSERVER_PASS="$(B64_ASSET_HOST_GIT_PASSWORD)"																			 \
		EDAADM_REPOSERVER_INSECURE=true																									 \
		EDAADM_ARTIFACTSERVER="$$$${_ASSET_HOST_ARTIFACTS}"																				 \
		EDAADM_ARTIFACTSERVER_USER="$(B64_ASSET_HOST_ARTIFACTS_USERNAME)"																 \
		EDAADM_ARTIFACTSERVER_PASS="$(B64_ASSET_HOST_ARTIFACTS_PASSWORD)"																 \
		EDAADM_ARTIFACTSERVER_INSECURE=true																								 \
		$(EDAADM) bundle gen-auth -o $$$${dest_auth} --force																			;\
		$(EDAADM) bundle load \
		-f $(2) \
		-l $$$${from} \
		--dest-config $$$${dest_auth}																									;\
		echo "--> [LOAD] Loaded from $1"																								;\
	}
endef

# Generate all of the load/save targets for the bundle files in TOP_DIR/
$(foreach bundle,$(ALL_BUNDLES),$(eval $(call gen-targets,$(bundle),$(TOP_DIR)/$(bundle).yaml)))
# Generate all of the load/save targets for the found user bundles in the user-bundles/ directory
$(foreach userbundle,$(USER_BUNDLES),$(eval $(call gen-targets,user-$(userbundle),$(USER_BUNDLES_DIR)/$(userbundle).yaml)))

## Bulk targets
## HELP_ENTRIES tuples: target|description, separated by ::
## $1 is the name/prefix to use in the target - it must be a single word in lowercase
##    the following targets will be generated:
##    save-<name>-bundles
##    load-<name>-bundles
##    ls-<name>-bundles
## $2 is the list of bundles to generate the targets for
## $3 is the description of the bundles
## $4 is an optional prefix to the name of the bundle file target name, it is the same prefix used in the target name generated by gen-targets - it must be a single word in lowercase
## ----------------------------------------------------------------------------|
define generate-bulk-targets-from-list
LIST_SAVE_$(1)_BUNDLES := $(addprefix save-$(4),$(2))
LIST_LOAD_$(1)_BUNDLES := $(addprefix load-$(4),$(2))

.PHONY: check-$(1)-bundles-exist
check-$(1)-bundles-exist: | $(BASE)
	@{	\
		if [[ -z "$(2)" ]]; then																						 \
			echo "--> ERROR: No $(1) bundles found" && exit 1															;\
		fi																												;\
		for bundle in $(sort $(2)); do																					 \
			bundle_file="$(TOP_DIR)/$$$${bundle}.yaml"																	;\
			[[ "$(4)" == "user-" ]] && bundle_file="$(USER_BUNDLES_DIR)/$$$${bundle}.yaml"								;\
			if [[ ! -f "$$$${bundle_file}" ]]; then echo "--> ERROR: Bundle $$$${bundle} does not exist!" && exit 1; fi	;\
		done																											;\
	}

HELP_ENTRIES+=save-$(1)-bundles|Save $(3)::
.PHONY: save-$(1)-bundles
save-$(1)-bundles: | check-$(1)-bundles-exist $$(LIST_SAVE_$(1)_BUNDLES)

HELP_ENTRIES+=load-$(1)-bundles|Load $(3)::
.PHONY: load-$(1)-bundles
load-$(1)-bundles: | check-$(1)-bundles-exist $$(LIST_LOAD_$(1)_BUNDLES)

HELP_ENTRIES+=ls-$(1)-bundles|List $(3)::
.PHONY: ls-$(1)-bundles
ls-$(1)-bundles: | $(BASE)
ifeq ($(1),default)
	@echo "--> Default eda core version to load/save: EDA_CORE_VERSION=$(EDA_CORE_VERSION), EDA_APPS_VERSION=$(EDA_APPS_VERSION) K8S_VERSION=$(K8S_VERSION)"
else ifeq ($(1),k8s)
	@echo "--> K8s bundle for EDA_CORE_VERSION=$(EDA_CORE_VERSION) (K8S_VERSION=$(K8S_VERSION))"
else ifeq ($(1),storage)
	@echo "--> Storage bundle for the current release"
endif
	@{	\
		if [[ -z "$(2)" ]]; then echo "--> ERROR: No $(1) bundles found" && exit 1; fi									;\
		echo "--> List of $(1) bundles:"																				;\
		for bundle in $(sort $(2)); do																					 \
			bundle_file="$(TOP_DIR)/$$$${bundle}.yaml"																	;\
			line="    $(4)$$$${bundle}"																					;\
			[[ "$(4)" == "user-" ]] && bundle_file="$(USER_BUNDLES_DIR)/$$$${bundle}.yaml"								;\
			[[ ! -f "$$$${bundle_file}" ]] && line="$$$${line} (warning: bundle does not exist)"						;\
			echo "$$$${line}"																							;\
		done																											;\
	}
endef

$(eval $(call generate-bulk-targets-from-list,all,$(ALL_BUNDLES),'all of the bundles found in  $(TOP_DIR)'))
$(eval $(call generate-bulk-targets-from-list,default,$(DEFAULT_BUNDLES),'the selected set of default bundles'))
$(eval $(call generate-bulk-targets-from-list,connect,$(CONNECT_BUNDLES),'the connect app bundles'))
$(eval $(call generate-bulk-targets-from-list,exporter-app,$(EXPORTER_BUNDLES),'bundles that export data from the system'))
$(eval $(call generate-bulk-targets-from-list,importer-app,$(IMPORTER_BUNDLES),'bundles that import data into the system'))
$(eval $(call generate-bulk-targets-from-list,notification-app,$(NOTIFICATION_BUNDLES),'bundles that send notifications about the system'))
$(eval $(call generate-bulk-targets-from-list,sim,$(SIM_BUNDLES),'bundles for use in digital twins'))
$(eval $(call generate-bulk-targets-from-list,user,$(USER_BUNDLES),'bundles provided by the user in $(USER_BUNDLES_DIR)',user-))
$(eval $(call generate-bulk-targets-from-list,k8s,$(K8S_BUNDLE),'the k8s bundle for the current release'))
$(eval $(call generate-bulk-targets-from-list,storage,$(STORAGE_BUNDLE),'the storage bundle for the current release'))

## File targets
## ----------------------------------------------------------------------------|
$(OUTPUT_DIR): | $(BASE)
	@mkdir -p $(OUTPUT_DIR)

.PHONY: download-tools
download-tools: | $(TOOLS) $(EDAADM) ## Download the edaadm tool use EDAADM=<path> to override 

$(TOOLS): | $(BASE)
	mkdir -p $(TOOLS)

$(EDAADM): | $(TOOLS)
	@$(call download-bin,$(EDAADM),$(EDAADM_SRC))


##@ Helper targets

.PHONY: check-load-params
check-load-params:
ifndef ASSET_HOST
	@$(call check-if-var-is-defined,ASSET_HOST_GIT)
	@$(call check-if-var-is-defined,ASSET_HOST_REGISTRY)
	@$(call check-if-var-is-defined,ASSET_HOST_ARTIFACTS)
else
	@$(call check-if-var-is-defined,ASSET_HOST)
endif
	@$(call check-if-var-is-defined,B64_ASSET_HOST_GIT_USERNAME)
	@$(call check-if-var-is-defined,B64_ASSET_HOST_GIT_PASSWORD)
	@$(call check-if-var-is-defined,B64_ASSET_HOST_ARTIFACTS_USERNAME)
	@$(call check-if-var-is-defined,B64_ASSET_HOST_ARTIFACTS_PASSWORD)
	@$(call check-if-var-is-defined,B64_ASSET_HOST_REGISTRY_USERNAME)
	@$(call check-if-var-is-defined,B64_ASSET_HOST_REGISTRY_PASSWORD)

# This target first gets the help entries for targets that are defined in the Makefile and sorts them
# Then it gets the help entries for the generated bulk targets which are stored in the HELP_ENTRIES variable
# Both are fed into the same stdout stream for formatting, 'column' is removed since it may not be available 
.PHONY: help
help:  ## Show the help menu
	@{ \
		sed -ne 's/^\([^[:space:]]*\):.*## \(.*\)/\1|\2/p' $(MAKEFILE_LIST) | sort			;\
		echo '$(HELP_ENTRIES)' | sed 's/::/\n/g' | sed '/^$$/d' | sed 's/^[[:space:]]*//'	;\
		downloaded_tool_message=""															;\
		if [[ ! -f $(EDAADM) ]]; then														 \
			downloaded_tool_message="($(EDAADM) isn't downloaded - run make download-tools)";\
		else																				 \
			downloaded_tool_message="Downloaded $$($(EDAADM) version | grep 'CLI')"			;\
		fi																					;\
		echo "ADM Version|Expected: $(EDAADM_VERSION), $${downloaded_tool_message}"			;\
	} | while IFS='|' read -r target desc; do printf '%-40s | %s\n' "$$target" "$$desc"; done

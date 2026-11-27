<template>
    <div class="flex-1">
        <Header/> 
        <section class="grid grid-cols-1 md:grid-cols-3 gap-2.5 px-4 pt-[38px] pb-8">
            <article class="bg-white border border-create-border rounded-lg p-2.5 min-h-[170px] flex flex-col gap-3">
                <div class="flex flex-col gap-2">
                    <h2 class="px-2 py-1 text-xs font-medium text-grey-900">Create catalogs</h2>
                    <p class="px-2 py-1 text-xs text-grey-text">Create new catalog to add porduct and generate content.</p>
                </div>
                <Bouton class="w-full mt-auto"/>
            </article>

            <article class="bg-white border border-card-border rounded-lg p-2.5 min-h-[170px] flex flex-col gap-3">
                <div class="flex items-center justify-between gap-2 min-h-[58px]">
                    <h2 class="text-lg font-semibold">Christmas 2024</h2>
                    <span class="w-10 h-10 shrink-0 flex items-center justify-center text-grey-text">...</span>
                </div>
                <ul class="flex flex-wrap gap-2">
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">Sneakers</li>
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">boots</li>
                </ul>
                <div class="mt-auto">
                    <p class="py-1 text-xs text-grey-text">Created on 12.27.2024</p>
                    <p class="py-1 text-xs font-medium text-grey-900">254 products</p>
                </div>
            </article>

            <article class="bg-white border border-card-border rounded-lg p-2.5 min-h-[170px] flex flex-col gap-3">
                <div class="flex items-center justify-between gap-2 min-h-[58px]">
                    <h2 class="text-lg font-semibold">A very big title for a catalog with many thing</h2>
                    <span class="w-10 h-10 shrink-0 flex items-center justify-center text-grey-text">...</span>
                </div>
                <ul class="flex flex-wrap gap-2">
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">Sneakers</li>
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">boots</li>
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">Belt</li>
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">Socks</li>
                    <li class="bg-tag-bg border border-contour rounded px-[9px] py-px text-xs">+3</li>
                </ul>
                <div class="mt-auto">
                    <p class="py-1 text-xs text-grey-text">Created on 12.27.2024</p>
                    <p class="py-1 text-xs font-medium text-grey-900">254 products</p>
                </div>
            </article>


        </section>  
    </div>
</template>
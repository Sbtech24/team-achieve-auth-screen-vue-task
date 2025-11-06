<script setup lang="ts">
import { ref } from "vue";
import loginImg from "../assets/login-img.png";
import logo from "../assets/logo.png";

import { EyeIcon, EyeSlashIcon } from "@heroicons/vue/24/solid";

const email = ref("");
const password = ref("");
const showPassword = ref(false);
const rememberMe = ref(false);
</script>

<template>
  <div id="app">
    <div class="min-h-screen flex">
      <!-- Left side - Image and branding -->
      <div
        class="hidden md:flex flex-col gap-3 h-screen p-20 justify-center bg-[#F8EAFF]"
      >
        <img :src="logo" alt="logo" width="150" />
        <img :src="loginImg" alt="login-img" />

        <div class="mx-auto w-full text-center">
          <p class="text-[#61227D] text-lg font-semibold">Team Achieve</p>
          <p class="text-[#5E5E5E]">
            Your perfect solution for funding your desires
          </p>
        </div>
      </div>

      <!-- Right side - Login form -->
      <div class="w-full lg:w-1/2 flex items-center justify-center p-8">
        <div class="w-full max-w-md">
          <!-- Mobile logo -->
          <img
            :src="logo"
            alt="logo"
            width="200"
            class="mx-auto mb-2.5 md:hidden"
          />

          <div class="text-center mb-8">
            <h1 class="text-3xl font-bold text-[#61227D] mb-3">Welcome Back</h1>
            <p class="text-[#5E5E5E]">
              Enter your email address and password to access your account.
            </p>
          </div>

          <div class="space-y-6">
            <div>
              <label for="email" class="block text-gray-700 font-medium mb-2">
                Email Address <span class="text-red-500">*</span>
              </label>
              <input
                type="email"
                id="email"
                v-model="email"
                placeholder="Enter your email"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent"
              />
            </div>

            <div>
              <label
                for="password"
                class="block text-gray-700 font-medium mb-2"
              >
                Password <span class="text-red-500">*</span>
              </label>
              <div class="relative">
                <input
                  :type="showPassword ? 'text' : 'password'"
                  id="password"
                  v-model="password"
                  placeholder="Enter your password"
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent pr-12"
                />
                <button
                  @click="showPassword = !showPassword"
                  class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-500 hover:text-gray-700"
                  type="button"
                >
                  <EyeIcon v-if="!showPassword" class="w-5 h-5" />
                  <EyeSlashIcon v-else class="w-5 h-5" />
                </button>
              </div>
            </div>

            <div class="flex items-center justify-between">
              <label class="flex items-center gap-2 cursor-pointer">
                <input
                  type="checkbox"
                  v-model="rememberMe"
                  class="w-4 h-4 text-purple-600 border-gray-300 rounded focus:ring-purple-500"
                />
                <span class="text-gray-700">Remember me</span>
              </label>
              <a
                href="#"
                class="text-purple-700 hover:text-purple-900 font-medium"
              >
                Forgot Password?
              </a>
            </div>

            <button
              class="w-full bg-[#61227D] hover:bg-purple-800 text-white font-semibold py-3 rounded-lg transition-colors duration-200"
            >
              Sign in
            </button>

            <p class="text-center text-gray-600">
              Don't have an account?
              <a
                href="#"
                class="text-[#61227D] hover:text-purple-900 font-semibold"
              >
                Sign up
              </a>
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
